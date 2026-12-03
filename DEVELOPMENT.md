# Appstack Unity SDK development guide

This document is for package maintainers and contributors. Integrators should
start with [README.md](README.md).

## Package layout

The repository root is the Unity Package Manager package root:

- `Runtime/` contains the public C# API and platform bridges.
- `Runtime/Plugins/Android/` contains the Java bridge and keep-rule source.
- `Runtime/Plugins/iOS/` contains the Swift C-ABI bridge.
- `Editor/` contains dependency declarations and generated-project hooks.
- `Tests/Editor/` contains Unity Test Framework editor tests.
- `Tests~/Native/` contains native bridge contract fixtures excluded from Unity
  import and release archives.
- `Tests~/Integration/` contains the clean Unity player build and runtime
  fixture, also excluded from Unity import and release archives.
- `Samples~/` and `Documentation~/` contain integrator-facing package content.
- `api~/` holds the committed public API baseline, and `scripts~/` the
  maintainer scripts that generate and check it.

Keep all Unity `.meta` files committed. Generate a new unique GUID for every new
asset; never copy a GUID from an existing metadata file.

## Supported package contract

The initial public API is defined by `Runtime/AppstackSDK.cs`:

- `Configure(apiKey, logLevel, customerUserId)`
- `SetCustomerUserId(customerUserId)`
- `ClearCustomerUserId()`
- `DeleteUserData()`
- `SendEvent(eventType, eventName, parameters)`
- `EnableAppleAdsAttribution()`
- `GetAppstackId()`
- `IsSdkDisabled()`
- `GetAttributionParams(onSuccess, onError)`

Do not expose additional native APIs without an explicit cross-wrapper contract
decision. In particular, native testing helpers and development proxy controls
must remain internal.

Cross-platform behavior that must remain aligned:

- Wrapper version: `AppstackVersion.WrapperVersion`, generated as
  `unity-<package.json version>` by `scripts~/set-version.mjs`. C# passes this
  value to both native bridges, and an editor test verifies its package-version
  component against `package.json`.
- Log levels: `0=DEBUG`, `1=INFO`, `2=WARN`, `3=ERROR`; iOS maps warning to
  error.
- Only `CUSTOM` events forward a caller-supplied event name.
- Customer user id: `Configure` treats blank as "not provided" and never clears,
  while `SetCustomerUserId` treats blank as an explicit clear. Because C# cannot
  marshal a null string cleanly, the empty string is the clear marker on the
  `setCustomerUserId` native entry points only, and both bridges map it to
  null/nil. `ClearCustomerUserId()` is a Unity-only spelling of
  `SetCustomerUserId(null)`, added because C# call sites read better with it; it
  adds no behavior the other wrappers lack.
- Native event-type parsing is case-insensitive and locale-independent.
- Attribution and user-data deletion callbacks support concurrent requests and
  return to the captured synchronization context when available.
- Strings crossing the iOS C boundary are UTF-8 and must be released through
  the matching bridge function.
- The first successful `Configure` call wins inside the Unity wrapper. Exact
  repeats are silent, conflicting repeats warn without logging credentials, and
  native failures remain retryable.

## Public API baseline

`api~/Appstack.Runtime.api.cs` is the committed baseline of the public C# API,
checked in CI and label-gated on PRs; [RELEASING.md](RELEASING.md#public-api-baseline)
covers both and how to update it. The `~` keeps Unity from importing the
folder, as with `scripts~/` and `Tests~/`.

`scripts~/api-dump/` generates the baseline with Roslyn from source, so it
needs only the .NET 8 SDK (or newer), not Unity or its engine assemblies.
Engine types stay unresolved and print by their short name. The tool fails if
the public surface differs between the editor, Android, iOS, and no-platform
compilations: keep platform-specific code internal.

`Tests/Editor/AppstackPublicApiSnapshotTests.cs` is the in-editor counterpart,
read from the compiled assembly. Update its expected snapshot in the same
change as the baseline.

## Auto-initialization architecture

`AppstackAutoInitializationSettings` is an internal runtime `ScriptableObject`
created at `Assets/Appstack/Resources/AppstackSettings.asset` through **Edit →
Project Settings → Appstack**. Do not add a public create-asset menu: the
provider owns the single canonical asset and installing the package must not
create it.

`AppstackAutoInitializer` loads the asset before the first scene and resolves
the current platform and environment without a scene object. The runtime
assembly is marked `AlwaysLinkAssembly`, and the startup type and callback are
preserved for IL2CPP stripping. Missing settings, disabled auto-init, disabled
platforms, the Editor, and unsupported platforms are intentional no-ops.

Automatic environment selection uses `Debug.isDebugBuild`; Editor build
validation uses the `BuildOptions.Development` flag. Development may use its
production key only through the explicit fallback setting, while production
never falls back. The pre-build validator checks only the current target and
blocks enabled auto-init builds whose key cannot resolve.

The settings must never contain a customer user ID. That value remains owned by
the application's login/logout lifecycle. Build Profile overrides, CI key
injection, and environment variables are intentionally deferred.

## Native dependencies

Dependency versions are declared in the platform-specific editor integration:

- Android: `tech.appstack.android-sdk:appstack-android-sdk:1.12.0` in
  `Editor/AppstackDependencies.xml`
- iOS: `AppstackSDK` Swift package product at `4.10.0` in
  `Editor/AppstackIOSPostProcessBuild.cs`

When either native dependency changes, update the corresponding editor
integration, public setup documentation, changelog, and validation fixtures
together.

## Android architecture

`Runtime/AppstackAndroidBridge.cs` caches the Java bridge class and exposes a
single C# boundary for native operations. The C# caller obtains
`UnityPlayer.currentActivity.applicationContext` for configuration; the Java
bridge has no direct `UnityPlayer` dependency.

`AppstackUnityBridge.java` calls the Android wrapper entry point
`configureWrapper` and adapts the SDK's suspend attribution API through a Kotlin
`Continuation`. This Java-source bridge is intentional for the first release.
Moving it into an AAR published from the Android SDK repository is deferred.

R8 reaches the bridge through JNI, so its class and callback interface need keep
rules. `Runtime/Plugins/Android/proguard-user.txt` is the source of those rules.
Unity does not consume that file directly from a UPM package. Instead,
`AppstackAndroidPostGenerateGradleProject` merges the rules into the generated
`unityLibrary/proguard-unity.txt` file.

The merge must remain idempotent, preserve existing line endings and UTF-8 BOM
state, avoid joining another plugin's final line, and run late enough to reduce
the chance of a later writer replacing the file.

## iOS architecture

`AppstackUnityBridge.swift` exports wrapper-neutral C symbols with `@_cdecl` and
imports the native SDK through `@_spi(AppstackInternal)`. It configures the
native SDK with the Unity wrapper version and owns any C strings returned to C#
until `AppstackUnityFreeCString` releases them.

`AppstackIOSPostProcessBuild` adds the exact-version Swift package reference,
links the product to `UnityFramework` so the bridge compiles, and links it to
the application target so Xcode embeds and signs the dynamic framework. It also
sets the Swift language version and enables Swift standard-library embedding on
the application target.

The `4.10.0` Swift package uses its binary XCFramework. Its private Swift
interfaces expose the `AppstackInternal` SPI used by this bridge. The native
contract fixture compiles the production bridge against the exact tagged binary
and must pass before adopting any future binary SDK tag.

That binary is the checksummed release artifact named by the tag's
`binaryTarget(url:checksum:)`, not the `AppstackSDK.xcframework` directory still
committed in the distribution repository. The committed directory is vestigial
and does not track the tag, so it must not be used to validate a pin.

Do not manually add Apple system frameworks in the Unity postprocessor; the
native Swift package owns its linker requirements.

## Internal development proxy

For internal testing only, the bridges read `APPSTACK_DEV_PROXY_URL` from:

- iOS: the application `Info.plist`.
- Android: application manifest `<meta-data>`.

The value is routed through native internal APIs. It is intentionally absent
from the public Unity API and integrator documentation.

## Testing

Run the editor tests through the Unity Test Runner, then validate from a clean
Unity 6 project using a local `file:` package dependency.

Run the deterministic native bridge contracts as described in
`Tests~/Native/README.md`. They compile the production Java bridge against the
published Android artifact, exercise it against recording JVM stubs, compile
the production Swift bridge against the exact tagged XCFramework, run its Swift
contract tests, and verify its exported C symbols.

Run the generated-player validation fixture as described in
`Tests~/Integration/README.md`. It imports this repository into a clean Unity 6
project, builds development and minified release Android players, exports and
compiles an iOS player, and inspects the generated outputs for the required
bridge, keep-rule, SPM, target-linking, and framework-embedding contracts.

Run the runtime integration fixture from the same document on an iPhone
Simulator and an attached Android target. It launches a clean IL2CPP player
against a local recording backend and validates configuration, ID/status
access, native attribution matching, successive callback delivery on Unity's
main thread, and the exact custom-event wire payload. It uses a dummy API key
and must never be changed to use production credentials. Android's pinned SDK
requires HTTPS for `match_url`, so the runner generates and temporarily trusts
its own local test certificate; that trust resource must remain confined to
`Tests~/Integration/`.

Android validation:

1. Resolve dependencies and compile a development player.
2. Exercise configure, standard and custom events, ID/status access, and
   multiple simultaneous attribution requests.
3. Verify callbacks called from the main thread return to the main thread.
4. Build a minified release player and confirm the generated ProGuard file has
   exactly one Appstack block and the JNI bridge remains callable.

iOS validation:

1. Export a fresh Xcode project and confirm the Swift package resolves.
2. Confirm the `AppstackSDK` product and Swift bridge compile in
   `UnityFramework`.
3. Confirm the built `.app` contains a signed
   `Frameworks/AppstackSDK.framework`.
4. Build or archive for a physical device.
5. Exercise the same public API operations and verify attribution callback
   threading and UTF-8 values.

Remove any ad-hoc compilation harnesses created under `/tmp` after local checks.

## Deferred native work

- Move the Android Java bridge into a separately published wrapper AAR with
  consumer keep rules.
- Revisit how the Android application context is acquired in the native SDK.
- Verify the iOS native SDK privacy manifest in a Unity export. The native SDK
  declares its required-reason API usage as of `4.5.1`.
- Rebuild the iOS binary distribution with its current SPI declarations before
  adopting a binary Swift package target.
- Add wrapper-contract tests to the native repositories and align sibling
  wrappers opportunistically.
