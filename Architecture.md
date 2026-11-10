The library is organized by feature area rather than by file type: every
stateful component is a plain interface (internal unless a host app needs
it directly) with one `*Impl` providing it, grouped into a package for the
concern it covers. `UsbAudioManager`/`UsbAudioManagerImpl`, `SessionState`,
`UsbAudioTuning`, and `UsbDacPreferences` stay at the package root since
they're used across every feature rather than belonging to one.

| Package | Class | Role |
| --- | --- | --- |
| (root) | `UsbAudioManager` / `UsbAudioManagerImpl` | Entry point: orchestration only. Detects devices, manages permission, activates a session, and hands out the `AudioSink` the host wires into its player — every self-contained concern below is constructed here and delegated to. Publishes `capabilities: StateFlow<UsbDeviceCapabilities?>` and `blockPlayback: StateFlow<Boolean>` for a host's UI. |
| (root) | `SessionState` | Everything that decides whether the claimed interface/format needs reasserting, bundled into one comparable value instead of separately-named booleans. |
| (root) | `UsbAudioTuning` | Every tuning/config constant used across the library (timing margins, retry counts, buffer sizing) in one place instead of one private constant per class. |
| (root) | `UsbDacPreferences` | The settings contract the host app implements (enabled/bit-perfect toggle, persisted volume) — no bundled persistence or DI framework. |
| `discovery` | `UsbDeviceDiscovery` / `Impl` | Tracks attached USB Audio Class devices and their permission state; owns the `ACTION_USB_DEVICE_ATTACHED`/`_DETACHED`/permission-result `BroadcastReceiver`. |
| `claim` | `UsbClaimController` / `Impl` | Who currently holds the raw USB interface — this library's own streaming path or Android's kernel-driver-backed USB-audio HAL — and the hand-off between them, including the fallback that fully releases the connection (rather than just reclaiming it) when HAL doesn't recognize the device within a bounded wait. |
| `activation` | `UsbDacActivator` / `Impl` | Walks a device's raw descriptors, resolves its UAC1/2/3 topology (from cache when possible), and fully configures a session — clock, power domain, mute/volume/mixer defaults, alt-setting — ready for playback with the interface still claimed. |
| `activation` | `UsbDacDescriptorCache` / `Impl` | Persists each device's resolved topology and Clock Source supported-rate ranges across activations, keyed by vendor+product ID, so a cache hit can shorten how long the raw claim needs to stay held. |
| `control` | `UsbVolumeController` / `Impl` | All hardware volume/mute decision logic: the Feature Unit read/write path, the unity-gain hand-off to Android's HAL, and mirroring with `STREAM_MUSIC` across route switches. |
| `control` | `UsbControlWriter` / `Impl` | Every live, user-facing read/write against the active session's adjustable controls (mute, volume, per-channel mixer gain) and republishing live control state from a fresh device read-back — the "Settings-screen control" concern. |
| `control` | `UsbControlState` | The live, read-only control-value snapshot `UsbControlWriter` publishes for a host's Settings UI. |
| `protocol` | `UacPlaybackTopology`, `UsbAudioDescriptorParserUac1/2/3`, `UsbAudioDescriptorHelper` | Parses a device's USB Audio Class configuration descriptor into the entities (clock source, feature unit, mixer unit, streaming formats, non-PCM alt settings) the rest of the library needs, one parser per UAC version plus the TLV-walking/byte-reading code genuinely shared between them. |
| `protocol` | `UsbAudioController` | Low-level UAC control-transfer calls (clock frequency, volume, mute, power domain) addressed by entity ID. |
| `streaming` | `UsbNative` / `usb_native.cpp` | Native isochronous transfer layer: raw `USBDEVFS_DISCONNECT`/URB submission, since `UsbDeviceConnection` doesn't expose either. |
| `streaming` | `UsbAudioOutput` / `UsbAudioOutputProvider` | Implements Media3's `AudioOutput`/`AudioOutputProvider`, handing a plain `DefaultAudioSink` a native isochronous stream to write to. |
| `streaming` | `RoutingAudioSink` | An `AudioSink` that picks, per track, between the direct USB path and a host-supplied fallback sink. |
| `streaming` | `IsoPacketScheduler`, `PcmRingBuffer`, `UsbPipelineStats` | Isochronous packet-size pacing math, the streaming thread's PCM ring buffer, and the live pipeline stats exposed for a host's diagnostics UI. |
| `abx` | `UsbAbxTester` / `Impl` | The blind ABX self-test: secretly routes a track bit-perfect or HAL-fallback, then asks the host app to guess which, scoring the result. |
| `diagnostics` | `UsbDiagnosticLog` / `Impl` | The timestamped, most-recent-first activation event log backing the manager's diagnostic log. |
| `debug` | `UsbAudioInspector` | A standalone manual descriptor-inspection tool, independent of the real activation path. |

The library has **no DI-framework dependency** — `UsbAudioManagerImpl`
takes a plain constructor behind the `UsbAudioManager` interface, and a
host using something like Hilt or Koin bridges it into its own graph with
an ordinary `@Provides`/factory method.

## Threading

`UsbAudioManager`'s public `StateFlow` properties (`capabilities`,
`playbackRoute`, `controlState`, `pipelineStats`, `diagnosticLog`,
`devices`, `blockPlayback`) are safe to collect from any thread or
coroutine context — `StateFlow`'s own value publication is thread-safe,
and several of them are updated from background threads internally (the
activation thread, the streaming thread, a dedicated volume-write
executor), not just from the thread that called into the manager.

Every mutating entry point (`start()`, `requestPermission()`,
`triggerActivation()`, `releaseClaim()`, and `UsbControlWriter`'s
`setVolume`/`setMuted`/`setMixerGain`) can also be called from any thread
— each one hands off to its own internal background thread/executor
rather than assuming the caller's thread, so there's no required
dispatcher to call them from. The one exception is `awaitActivation()`,
a `suspend fun` meant to be called from a coroutine (see [[Usage]]) — it
suspends for the real hardware activation round-trip rather than
blocking a thread.

See also: [[Usage]] for how a host app is expected to wire these pieces
together, [[Features and Status]] for what each package's behavior
currently covers on real hardware.
