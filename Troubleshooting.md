`diagnosticLog`/`UsbDiagnosticLog` is a most-recent-first, timestamped log
of activation events (attach, permission, claim, descriptor parse,
session ready, every reason a fallback happened) — read it first for
"why isn't bit-perfect mode active for this device/track." A clean
"DAC session ready" line followed by `playbackRoute` reporting
`PlaybackRoute.Direct` for the current track means it *is* working as
intended; most "it's not working" reports turn out to be a device/track
combination that was always going to fall back (see "What happens with
an unsupported device" below), not a bug.

`pipelineStats`/`UsbPipelineStats` is a live ring-buffer/USB-transfer
snapshot (`null` whenever nothing is genuinely streaming) —
`urbsSubmitted` climbing steadily at the expected rate with
`reapErrors`/`underrunCount` at or near zero is healthy; a
nonzero/climbing `underrunCount` with `bufferedBytes` near zero points
at the ring buffer starving (upstream decode/IO falling behind), while
`reapErrors` climbing instead points at the USB transfer layer itself
(device removed, cable fault, hub issue).

## What happens with an unsupported device

A device with no `USB_CLASS_AUDIO` interface at all never appears in
`devices` — it's filtered out at discovery, silently, with no log line
and no error, since it's simply not a USB audio device as far as this
library is concerned.

A device that *does* declare a USB Audio Class interface but fails
descriptor parsing (malformed/unusual-enough descriptors) logs the
failure to `diagnosticLog` and `UsbDacActivator.activate()` returns
`null` — the device shows up in `devices`, permission can be granted for
it, but activation never succeeds and every track falls back to the host
app's normal audio path. Neither case throws an exception out of the
public API.

An Asynchronous-sync-type device (see [[Features and Status]]) is **not**
an unsupported-device case — it's expected to activate and stream
normally, just without real-hardware verification of the feedback-clocked
rate correction yet.

See also [[Features and Status]] for the current known limitations, and
[[Architecture]] for which package owns the behavior behind a given log
line.
