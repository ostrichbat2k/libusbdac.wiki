## Status

Extracted from and originally developed/hardware-tested inside
[Auxio](https://github.com/OxygenCobalt/Auxio), an open-source Android
music player (this fork's USB DAC work:
[ostrichbat2k/Auxio](https://github.com/ostrichbat2k/Auxio), branch
`dev`). Confirmed working end-to-end on real hardware as a standalone
library.

Devices tested against: a FiiO Snowsky Tiny A (UAC2, High-Speed), a
generic "AB13X USB Audio" dongle (UAC1, Full-Speed, 8000/48000 Hz only),
and wired EarPods presenting a UAC3 interface (Full-Speed). Every device
seen so far negotiates Synchronous or Adaptive isochronous mode — the
Asynchronous/feedback-clocked path added for #25 has no real-hardware
verification yet; it only activates for a genuinely Asynchronous device
with a feedback endpoint, and every other device takes the unchanged,
already-verified code path. DSD alt-settings are parsed and shown in the
`UsbDeviceCapabilities` snapshot but are never actually played back —
`UsbAudioOutputProvider` only matches PCM formats for playback routing.

## Versioning

This project is **pre-1.0**: it follows no formal semver guarantee yet,
and a breaking API change may land between tags without a major-version
bump. If you depend on this via JitPack, pin to an exact tag or commit
(`com.github.ostrichbat2k:libusbdac:<tag-or-sha>`) rather than a version
range. See
[CHANGELOG.md](https://github.com/ostrichbat2k/libusbdac/blob/master/CHANGELOG.md)
for what changed between releases, including unreleased changes on
`master`.

Going-forward policy (informal, until 1.0): a `0.x` bump may break the
public API; reaching `1.0` is this project's commitment to semver from
then on.

## Features

- UAC 1.0, 2.0, and 3.0 descriptor parsing (clock sources/entities,
  feature units, mixer units, power domains, per-format bit depth and
  sample rates).
- Per-track dynamic format matching: a device offering multiple bit
  depths (e.g. 16-bit and 24-bit alt-settings) switches alt-setting per
  track instead of locking the whole session to one fixed format, and
  the clock-frequency `SET_CUR` is re-applied on every genuinely new
  track rather than assumed from a cached rate.
- High/full-speed-aware isochronous pacing (125µs vs. 1ms packet
  scheduling), with explicit wall-clock pacing rather than trusting the
  kernel's URB completion timing alone.
- Hardware volume/mute control via the device's Feature Unit, including
  graceful handling of devices whose `GET_CUR` readback doesn't work —
  and kept mirrored with Android's `STREAM_MUSIC` volume across route
  switches, so loudness doesn't jump just because a track moved between
  the DAC's own hardware gain and the system mixer.
- Falls back to the host app's normal audio path per-track (not per
  session) for formats the device can't take directly, and releases the
  USB claim back to the kernel driver while idle so Android's own USB
  audio HAL can use the same physical device. Release/reclaim ordering
  matches what the kernel's USB Audio Class driver actually requires
  (control vs. streaming interface), so toggling bit-perfect mode or
  unplugging mid-track never permanently wedges the device's fallback
  path.
- Never permanently evicts a composite device's non-audio interfaces
  (e.g. an inline remote's HID interface) — the kernel-driver detach
  needed to claim the audio interfaces hands everything else straight
  back.
- A read-only `UsbDeviceCapabilities` snapshot (vendor/product IDs, the
  playback topology, and every interface on the device's active
  configuration with its class and role) for a host app's own
  Capabilities/about screen, independent of whether bit-perfect mode
  ever actually activates. Non-PCM alt settings a device declares (e.g.
  raw DSD) are parsed and included in this snapshot too, rather than
  being silently dropped the way they are from playback selection.
- Optional built-in blind ABX test mode: secretly alternates bit-perfect
  and fallback routing per track (reusing the same per-track routing
  path, no mid-track switching), tracks a running correct/total score,
  and keeps the two routes' loudness forced in sync for the duration of
  a trial so level alone can't give away the hidden answer.
- A user-configurable max-volume safety cap, and a manual DAC
  release-control mode that opts out of auto-release-to-kernel on pause.

## Known limitations

- The Asynchronous/feedback-clocked isochronous path (#25) has no
  real-hardware verification — every device tested so far is
  Synchronous or Adaptive.
- DSD alt-settings are parsed and shown in the `UsbDeviceCapabilities`
  snapshot but are never selected for playback; only PCM formats are
  matched for routing.
- Non-default `bInterval` values are parsed and used for pacing, but
  haven't been exercised against a device that actually declares one
  other than the common case.
- The streaming-loop hardening work (lost URB slots, busy-spin on device
  loss) is real-hardware-verified for the specific failure modes it
  targeted, not exhaustively fuzzed against every way a device can
  misbehave mid-stream.
- Multichannel (>2-channel) output is implemented (channel masks,
  Feature Unit/Mixer Unit loops all scale with the device's real channel
  count) but not hardware-verified against actual >2-channel hardware.

For the exact history of fixes behind these, see
[CHANGELOG.md](https://github.com/ostrichbat2k/libusbdac/blob/master/CHANGELOG.md).
For what a given symptom actually means at runtime, see
[[Troubleshooting]].
