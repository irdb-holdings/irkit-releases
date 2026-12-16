---
title: "Troubleshooting"
description: "Common issues and their fixes"
order: 25
---

## Initialize Fails / Blank Key or Company

`IRKit.initialize` and `Tap2Scan.initialize` throw `IllegalArgumentException` when the configuration's `subscriptionKey` or `analyticsCompany` is blank. Set `irkitSubscriptionKey` in `local.properties` and rebuild so `BuildConfig` updates, and pass the company identifier IRCODE gave you.

## Compile Error: Incompatible Kotlin Metadata, or minCompileSdk

The AARs need Kotlin 2.3 or newer and `compileSdk` 35 or newer. See [App Dependencies](../getting-started/dependencies.md#kotlin-and-compose-compiler).

## Code from an Older Release No Longer Compiles

Initialization, several `IRKitLens` callbacks and the public API changed in 26.24.0. See the [Migration Guide](migration-26-24-0.md).

## Art-card IRCODEs Are Not Recognized

Art cards are off by default: set `IRKitConfiguration(showsArtCards = true)`.

## IRKitMissingPermissionsException

`IRKit.initialize` no longer throws it: since 26.24.0 it does not check permissions, and the class is still in the API. Request `CAMERA`, `ACCESS_FINE_LOCATION` and `ACCESS_COARSE_LOCATION` before opening the lens.

## Unresolved IRKit Dependencies

- Confirm Maven URL `https://irdb-holdings.github.io/irkit-releases` is in your repository list
- Confirm the `irkitVersion` you requested has been published on that host
- Sync Gradle / invalidate caches, then rebuild

## Compose / ClassNotFound Issues Hosting IRKitLens

Enable Compose in the module, apply the Compose compiler plugin, and align with the sample Compose BOM + `activity-compose` versions.

## Lens Opens Then Blank / Crashes After Leave

Call `IRKitUI.deInitialize()` in the host Activity `onStop`, so queued analytics are sent. Do not re-initialize before opening the lens again: IRKit stays initialized, and a second `IRKit.initialize` is ignored.

## Tap2Scan Initialize Fails

Call `Tap2Scan.initialize(context, IRKitConfiguration(subscriptionKey, analyticsCompany))` before constructing `Tap2ScanLens`. Calling it again with a different key switches to that key.

## Tap2Scan Scan

Leave the video playing during scan. Do not pause in `onBeforeCapture`. See [Host-owned capture](../tap2scan/capture-modes.md#host-owned-capture).

## Inspecting SDK Traffic Through a Proxy

Since 26.25.0 the SDK checks every server certificate and hostname and never trusts a certificate on its own. A debugging proxy such as Charles that re-signs HTTPS traffic makes IRKit's requests fail until your app trusts the proxy's CA. For a debug build, install the proxy's root certificate on the device and trust user CAs only under `<debug-overrides>` in `res/xml/network_security_config.xml`:

```xml
<network-security-config>
    <debug-overrides>
        <trust-anchors>
            <certificates src="user" />
        </trust-anchors>
    </debug-overrides>
</network-security-config>
```

Release builds need no change.

## Need Library Version for Support

Use `IRKitUI.getBuildInfo().libraryVersion` (or `Tap2Scan.libraryVersion`), or the sample’s `BuildConfig.IRKIT_VERSION`. For detailed logs, set `IRKitConfiguration(enableDebugLogging = true)`.
