The SDL input translation layer converts host controller, keyboard, and mouse activity into Xbox 360 capabilities, state, vibration, and keystroke semantics. It separates physical device discovery from guest-user assignment so title policy can change without forking the SDL driver.

This page is one component of the **SDL Translation Layers**, alongside [[Windowing Layer]] and [[Audio]].

## Public Surface

| Header | Translation contract |
|---|---|
| `<rex/system/interfaces/input.h>` | Runtime-owned input dependency boundary |
| `<rex/input/input_system.h>` | Driver aggregation, state merge, and guest-facing queries |
| `<rex/input/input_driver.h>` | Physical or synthetic driver interface |
| `<rex/input/sdl/sdl_input_driver.h>` | SDL gamepad discovery and state translation |
| `<rex/input/device_assignment.h>` | Device-to-guest-user routing policy |
| `<rex/input/mnk/mnk_input_driver.h>` | Keyboard/mouse-to-controller translation |
| `<rex/input/state_merge.h>` | Multi-device Xbox state composition |

## Runtime Injection

`ReXApp` supplies the standard input stack by default:

```cpp
config.input_factory =
    REX_INPUT_BACKEND(rex::input::CreateDefaultInputSystem);
```

`Runtime` constructs and owns the resulting `IInputSystem`. After runtime construction, `ReXApp` attaches the active [[Windowing Layer]] and installs an active-state callback so gameplay input can be suppressed while modal SDK overlays own the event stream.

## Translation Pipeline

```text
SDL / XInput / MnK / NOP drivers
    -> host device identity and live ordinal
    -> DeviceAssignment policy
    -> Xbox state merge and active-device tracking
    -> XamInput guest exports
```

The default non-tool stack contains:

- the SDL gamepad backend on every platform when `input_backend = "sdl"`, which is the default;
- the XInput backend instead on Windows when `input_backend = "xinput"`;
- keyboard/mouse-to-controller translation; and
- a NOP synthetic fallback.

Selecting `xinput` on a non-Windows host currently leaves you with no physical-pad backend; MnK and NOP remain. Tool mode omits physical and MnK drivers and uses the NOP implementation.

## SDL Gamepad Translation

The SDL driver initializes the events and gamepad subsystems after a window becomes available. It installs an SDL event watch so controller changes remain observable even when another subsystem fills or drains the event queue.

The driver translates:

- hot-plug enumeration and removal;
- SDL GameControllerDB mappings from `hid_mappings_file`;
- host axes and buttons into `X_INPUT_STATE`;
- capabilities and battery information;
- Xbox virtual keys for the guest keystroke interface; and
- guest vibration into SDL rumble with renewal by subsequent requests.

Controller events are drained and applied under the driver lock. SDL operations requiring event pumping are marshalled through the UI thread.

## Device Identity

Each physical controller receives a stable ordinal while it remains connected. Removing controller zero does not promote controller one into its guest slot. A newly observed physical device takes the lowest ordinal not held by another live device.

The ordinal is therefore a live routing position, not durable identity: a disconnected ordinal may later be reused. Persist device identity through `DeviceId`, not ordinal.

Synthetic devices use a reserved ordinal and cannot displace the first physical controller from guest user zero.

## Assignment Policies

`<rex/input/device_assignment.h>` provides two standard translation policies:

| Policy | Guest-visible behavior |
|---|---|
| `SlotAssignment` | Physical ordinal N feeds guest user N; synthetic devices feed user 0 |
| `SharedAssignment` | Every device feeds user 0; users 1–3 report disconnected |

`SlotAssignment` is the multiplayer-compatible default. `SharedAssignment` suits single-player titles that poll only guest user zero and should accept every connected controller. Projects may implement `DeviceAssignment` for explicit profiles, seat selection, or another routing model.

## State Merge and Active Device

When several devices feed one user, `InputSystem` merges buttons, triggers, and stick state. Vibration is routed to every assigned physical controller; synthetic drivers do not make a failed physical rumble operation appear successful.

`ActiveDeviceTracker` records the assigned device that most recently produced meaningful input. Capability queries prefer that device, allowing prompt and glyph translation to follow the controller actually in use.

## Keyboard and Mouse Translation

The MnK driver translates keyboard keys and mouse movement into an Xbox controller. Its CVars govern activation, mouse-look, sensitivity, and controller-button bindings.

The driver consumes `WindowInputListener` events and uses relative mouse mode, capture, and cursor visibility where available. A title-native text field, console, or cursor may register a higher-z-order listener and consume events before MnK. It must still deliver matching release events to stateful lower layers or clear their state explicitly.

## Consumer Assignment Example

A single-player title may retain every standard driver while replacing only guest-user routing:

```cpp
config.input_factory = [](bool tool_mode)
    -> std::unique_ptr<rex::system::IInputSystem> {
  auto input = rex::input::CreateDefaultInputSystem(tool_mode);
  input->SetDeviceAssignment(
      std::make_unique<rex::input::SharedAssignment>());
  return input;
};
```

This preserves SDL/XInput discovery, MnK translation, hot-plug, state merge, and vibration behavior.

## Shutdown Order

Input drivers must detach their window listeners while the window remains valid. The generic `Window` close sequence emits `OnClosing`, allowing SDL and MnK drivers to detach before native destruction.

Natural `ReXApp` completion currently takes a different path: `OnDestroy()` directly destroys the window before releasing `Runtime`, and direct destruction does not emit `OnClosing`. The SDL driver consequently misses its explicit controller/event-subsystem shutdown path, while MnK retains its window pointer until runtime destruction.

A graceful, reusable host should explicitly close the window or detach input first, release the runtime second, and destroy the window only after no input driver retains it. The stock window-close path skips all of this by hard-exiting; see [[ReXApp#shutdown]].
