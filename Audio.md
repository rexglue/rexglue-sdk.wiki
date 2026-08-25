The SDL audio translation layer converts the Xbox 360 guest mix contract into SDL3 audio-stream submission and, ultimately, the active host playback format. Guest-facing XAudio/XMA exports remain independent of SDL; the backend is injected through `RuntimeConfig`.

This page is one component of the **SDL Translation Layers**, alongside [[Windowing Layer]] and [[Input]].

## Public Surface

| Header | Translation contract |
|---|---|
| `<rex/system/interfaces/audio.h>` | Runtime-owned audio dependency boundary |
| `<rex/audio/audio_system.h>` | Guest audio clients, XMA decoder, worker, and queue policy |
| `<rex/audio/audio_driver.h>` | Host output-driver interface |
| `<rex/audio/sdl/sdl_audio_system.h>` | Standard SDL audio-system factory target |
| `<rex/audio/sdl/sdl_audio_driver.h>` | SDL stream/device translation implementation |
| `<rex/audio/downmix.h>` | Host channel fold, surround policy, and output gain |

## Runtime Injection

`ReXApp` supplies the SDL backend by default:

```cpp
config.audio_factory =
    REX_AUDIO_BACKEND(rex::audio::sdl::SDLAudioSystem);
```

The factory is deferred because the audio system requires the live `FunctionDispatcher`. `Runtime` constructs and owns the resulting `IAudioSystem`, then initializes it after kernel exports and input but before VFS/GPU completion.

## Translation Pipeline

```text
guest XAudio/XMA exports
    -> AudioSystem worker and XMA decoder
    -> per-client AudioDriver queue
    -> SDL_AudioStream
    -> endian, layout, channel, format, and rate translation
    -> host playback device
```

The guest submits six planar, big-endian floating-point channels in Xbox order:

```text
front-left, front-right, center, LFE, back-left, back-right
```

SDL translates the submitted stream into the endpoint's sample rate and device format. ReXGlue retains responsibility for guest endianness, planar/interleaved layout, and channel policy.

## Endpoint and Channel Translation

The SDL driver initially requests six-channel floating-point output, queries the actual endpoint, and then selects its source policy:

- mono or stereo endpoints are reopened with a stereo source stream and receive the SDK's explicit 5.1 fold;
- surround endpoints receive six translated channels with an application-configurable matrix;
- an empty guest queue produces silence; and
- every consumed frame releases the guest-facing semaphore so mixer pacing follows device demand.

Initialization logs the endpoint name, channel count, sample rate, format, and submitted channel count. These values are the first diagnostic surface for device-specific translation failures.

## Downmix and Gain

`<rex/audio/downmix.h>` exposes thread-safe output-stage policy.

`StereoFold` controls center, surround, and LFE contributions plus final scaling. The defaults implement a conventional Lo/Ro fold: center and surround at approximately -3 dB, LFE omitted, and the combined result normalized.

`SurroundMix` controls center, surround, and LFE passthrough for multichannel endpoints. `SetOutputGain` applies a linear master gain to both paths.

The callback snapshots each parameter object before consuming a batch, preventing one setter from splitting an individual audio frame. The three global accessors acquire the shared mutex separately, however; several sequential setter calls are not one transaction and a callback may observe an intermediate combination.

## Queue Translation

`AudioSystem` supports multiple guest clients and maintains a bounded queued-frame policy. The SDL output driver pools frame buffers to avoid allocation in each callback cycle.

- A shallow queue minimizes latency but exposes guest mixer stalls as underruns.
- A deep queue tolerates scheduler stalls but increases audible latency.

Configure queue policy before `AudioSystem` construction. `audio_maxqframes` currently defaults to 8 and is clamped to the inclusive range 4–64 by the constructor. A title-specific default should preserve an explicit user override.

## Shutdown Order

SDL audio streams must stop before their queued buffers and synchronization primitives are released. Orderly `Runtime::Shutdown()` shuts down audio before destroying `KernelState`, `FunctionDispatcher`, or guest memory.

The stock window-close path hard-exits instead of running this teardown (see [[ReXApp#shutdown]]). An embeddable host that needs clean teardown must coordinate guest stop, stream stop, queue drain, and runtime destruction itself.
