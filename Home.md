# libusbdac

Native UAC1/2/3 USB audio output for Android.

Android's normal USB audio path goes through the kernel's USB Audio Class
driver and AudioFlinger, which gives an app no direct control over the
device beyond the system volume. `libusbdac` instead claims the USB
interface directly, parses the device's UAC1/2/3 descriptors itself, and
drives raw isochronous USB transfers from native code to deliver
bit-perfect PCM straight to the DAC's isochronous endpoint — bypassing
`AudioTrack`/the system mixer entirely for tracks the device can take
natively, and falling back to the normal Android audio path for anything
it can't (e.g. a sample rate the device doesn't support).

It plugs into [Media3](https://github.com/androidx/media) as an
`AudioOutputProvider`/`AudioOutput` pair, so a host app's existing
`DefaultAudioSink` buffering, retry, and stall-recovery logic applies to
USB output the same way it already does for normal `AudioTrack` output.

Extracted from and originally developed/hardware-tested inside
[Auxio](https://github.com/OxygenCobalt/Auxio) (this fork's USB DAC work:
[ostrichbat2k/Auxio](https://github.com/ostrichbat2k/Auxio), branch `dev`).

## Wiki contents

- **[[Architecture]]** — package-by-package map of the library (what
  owns what, and where to look for a given concern).
- **[[Usage]]** — installation, the settings contract, wiring a
  `RoutingAudioSink` into a player, and threading guarantees.
- **[[Features and Status]]** — what's implemented, which devices this
  has actually been hardware-tested against, and the current known
  limitations.
- **[[Troubleshooting]]** — reading `diagnosticLog`/`pipelineStats`, and
  what to expect from an unsupported or partially-supported device.
- **[[Building]]** — building the AAR standalone, running tests, and the
  native/CMake toolchain gotchas.
- **[[Contributing]]** — issue/branch/PR conventions used in this repo.

See also [README.md](https://github.com/ostrichbat2k/libusbdac#readme) and
[CHANGELOG.md](https://github.com/ostrichbat2k/libusbdac/blob/master/CHANGELOG.md)
in the main repo — this wiki expands on them rather than replacing them,
so when the two disagree the README/CHANGELOG are the source of truth for
exact behavior and version history.

## Status

Pre-1.0: no formal semver guarantee yet, and a breaking API change may
land between tags without a major-version bump. Pin to an exact tag or
commit if consuming via JitPack. See [[Features and Status]] for detail
and [CHANGELOG.md](https://github.com/ostrichbat2k/libusbdac/blob/master/CHANGELOG.md)
for what changed between releases.
