## Requirements

- `minSdk 24`.
- A USB Audio Class 1.0/2.0/3.0 compliant device and the Android USB
  permission for it (requested through the normal
  `UsbManager`/`ACTION_USB_PERMISSION` flow) — no root required.
- `androidx.media3:media3-exoplayer` on the host app's classpath.

### Host manifest / setup

The library's own `AndroidManifest.xml` declares nothing — USB host
support is optional per-device, so whether to declare
`<uses-feature android:name="android.hardware.usb.host" android:required="..."/>`
is the host app's call (`required="false"` if the app should still install
on devices without USB host support, falling back to no DAC output at
all).

Device discovery is runtime-only: `UsbDeviceDiscoveryImpl` registers its
own `BroadcastReceiver` for `ACTION_USB_DEVICE_ATTACHED`/`_DETACHED` when
`UsbAudioManager.start()` is called, and polls `UsbManager.deviceList` for
devices already attached at that point. There is no manifest-declared
`<uses-feature>`-plus-`usb_device_filter.xml`-plus attach `<intent-filter>`
auto-launch support — the host app has to already be running (or add that
manifest wiring itself) for `start()` to ever get called in response to a
device being plugged in while the app isn't.

## Installation

Published via [JitPack](https://jitpack.io/#ostrichbat2k/libusbdac) from
release tags.

```groovy
// settings.gradle
dependencyResolutionManagement {
    repositories {
        maven { url 'https://jitpack.io' }
    }
}

// build.gradle
dependencies {
    implementation 'com.github.ostrichbat2k:libusbdac:v0.1.0' // or any tag/commit
}
```

This project is **pre-1.0**: pin to an exact tag or commit
(`com.github.ostrichbat2k:libusbdac:<tag-or-sha>`) rather than a version
range — see [[Features and Status]] and
[CHANGELOG.md](https://github.com/ostrichbat2k/libusbdac/blob/master/CHANGELOG.md).

## Using it

```kotlin
// 1. Implement the settings contract however your app persists preferences.
class MyUsbDacPreferences : UsbDacPreferences {
    override val enabled: Boolean get() = /* ... */
    override val bitPerfectMode: Boolean get() = /* ... */
    override var volumeDb: Int? get() = /* ... */; set(value) { /* ... */ }
    override fun registerListener(listener: UsbDacPreferences.Listener) { /* ... */ }
    override fun unregisterListener(listener: UsbDacPreferences.Listener) { /* ... */ }
}

// 2. Construct the manager and let it track USB attach/detach + permission.
val usbAudioManager: UsbAudioManager = UsbAudioManagerImpl(context, MyUsbDacPreferences())

// 3. Wire a RoutingAudioSink into each audio renderer your player builds,
//    with your own normal AudioSink as the fallback.
val sink = RoutingAudioSink(usbAudioManager, fallback = DefaultAudioSink.Builder(context).build())

// 4. If playback is about to start right after a cold launch / permission
//    grant, give an in-flight activation a bounded chance to finish first
//    so the very first track doesn't lose the race and commit to fallback:
suspend fun beforeRestoringPlayback() {
    usbAudioManager.awaitActivation()
}
```

`UsbAudioOutput`'s own `pause()` schedules releasing the USB claim after a
short grace period (so a quick pause/resume doesn't pay the full hand-off
cost), but a host that knows playback stopped for a reason that *isn't*
momentary — most notably losing Android audio focus to another app —
should call `usbAudioManager.releaseClaim(delayMs = 0)` itself right away.
Audio focus loss in particular is worth reacting to immediately: Android
can grant the new app focus and let it start opening the device before
this app's own focus-loss callback even arrives, so every millisecond this
library still holds the claim after that point is a millisecond more that
the other app's first attempt is likely to fail.

For threading guarantees around the APIs used above, see the "Threading"
section of [[Architecture]]. For what to check when a device isn't going
bit-perfect, see [[Troubleshooting]].
