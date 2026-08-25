The windowing layer translates SDL3's process-global event and native-window model into ReXGlue's platform-neutral lifecycle, input-routing, DPI, and presentation-surface contracts. It owns no renderer. Its purpose is to isolate host window-system mechanics so runtime, overlay, and graphics code can operate against stable interfaces.

This page is one component of the **SDL Translation Layers**, alongside [[Audio]] and [[Input]].

## Public Header Map

| Header | Translation contract |
|---|---|
| `<rex/ui/window.h>` | Platform-neutral window state, lifecycle, sizing, cursor, and presenter attachment |
| `<rex/ui/window_listener.h>` | Lifecycle and ordered input-listener interfaces |
| `<rex/ui/windowed_app_context.h>` | UI-thread identity, dispatch queue, and loop termination |
| `<rex/ui/window_sdl.h>` | SDL-backed concrete window implementation |
| `<rex/ui/windowed_app_context_sdl.h>` | SDL event-loop and cross-thread wakeup implementation |
| `<rex/ui/surface.h>` | Native presentation-surface types and capability flags |
| `<rex/ui/style.h>` | SDK overlay palette and metrics |
| `<rex/ui/flags.h>` | Window, presenter, D3D12, and Vulkan CVar declarations—not C++ bit flags |

## Translation Topology

```text
SDLWindowedAppContext
    -> SDL event loop, UI-thread dispatch, and wakeups
WindowSDL
    -> SDL native window, host input events, DPI, and close lifecycle
Surface
    -> HWND, XCB, Wayland, or CAMetalLayer presentation identity
Presenter / application renderer
    -> swap-chain and frame presentation
ImmediateDrawer + ImGuiDrawer
    -> renderer-neutral SDK overlay commands
```

Consumers should depend on the neutral interfaces unless they are implementing a renderer or extending the SDL translation itself.

## UI-Thread Translation

`WindowedAppContext` identifies the UI thread and owns a thread-safe queue of functions destined for it.

| Method | Semantics |
|---|---|
| `CallInUIThreadDeferred` | Always enqueue; fire-and-forget |
| `CallInUIThread` | Execute immediately on the UI thread, otherwise enqueue |
| `CallInUIThreadSynchronous` | Execute on the UI thread and wait for completion |
| `ExecutePendingFunctionsFromUIThread` | Drain queued functions from the UI thread |
| `RequestDeferredQuit` | Request loop termination from any thread |
| `QuitFromUIThread` | Stop queue acceptance and terminate the loop |

`SDLWindowedAppContext` wakes `SDL_WaitEvent` with registered user events. Because `SDL_PushEvent` is thread-safe, guest, audio, and render workers may schedule UI work without introducing a polling loop.

Deferred callbacks may outlive captured state. Fence or drain pending work before destroying the referenced resources, and never synchronously wait on the UI thread for work whose completion also requires that thread.

## Window Lifecycle Translation

`Window` maintains an explicit phase machine covering closed, opening, open, pre-close notification, native destruction, and deletion. The SDL implementation translates host requests into this neutral sequence:

1. `Window::Create` constructs `WindowSDL`;
2. listeners are registered;
3. `Open` creates and shows the SDL window;
4. SDL events update neutral state and notify listeners;
5. a close request is offered to listeners and may be vetoed;
6. `OnClosing` runs while the native window remains valid;
7. presentation surfaces and the SDL window are destroyed; and
8. `OnAfterClose` completes the transition.

`ReXApp::OnWindowCloseRequested()` is the application-level veto point. A renderer with active guest workers should return `false`, coordinate shutdown, and request closure again only after no worker can access the surface.

The stock `ReXApp::OnClosing()` does not return: it hard-exits after cooperative title termination (see [[ReXApp#shutdown]]), bypassing native-window destruction, `OnAfterClose`, and C++ teardown. Natural guest completion instead reaches `OnDestroy()`, which deletes the window directly without emitting the generic `OnClosing` listener notification - a distinction that matters for SDL input detachment; see [[Input#shutdown-order]].

## Size, DPI, and Display Translation

The API deliberately distinguishes:

- desired logical size: DPI-independent application dimensions;
- actual logical size: current pixel extent translated through display scale;
- actual physical size: swap-chain dimensions in pixels; and
- DPI/display-scale changes caused by moving between displays.

Renderers must size swap-chain resources from `GetActualPhysicalWidth()` and `GetActualPhysicalHeight()`. UI layout normally consumes logical dimensions or ImGui display scaling.

On macOS, SDL coordinates are Cocoa logical points and the backing scale determines physical pixels. Windows and X11 initial dimensions are translated explicitly between logical and physical units.

## Neutral Window State

The platform-neutral interface translates or exposes:

- open and close requests;
- fullscreen state and monitor selection;
- title and icon changes;
- focus, minimization, and restoration;
- mouse capture and relative mouse mode;
- cursor visibility, auto-hide, and recentering;
- explicit text-input and IME activation;
- presenter attachment; and
- paint requests.

Text input is opt-in. Leaving it active during button-only gameplay may summon IME candidate windows or on-screen keyboards that the title did not request.

## Event and Input Translation

`WindowListener` receives lifecycle, focus, DPI, monitor, resize, minimize, restore, paint, and file-drop events. `WindowInputListener` receives keyboard, character, mouse, wheel, and touch abstractions.

Input listeners are ordered by z-index from highest to lowest. A handled event does not reach lower layers, allowing modal overlays to interpose on gameplay input. Stateful consumers must account for matching release events; suppressing key-up after a lower listener observed key-down can leave the lower layer latched until focus changes.

Touch is currently an abstract capability rather than an SDL-complete one. `WindowInputListener::OnTouchEvent` and ImGui touch handling exist, but the SDL loop does not translate finger events into `TouchEvent`. Keyboard, text, mouse, wheel, file-drop, window, and quit events are translated.

## Native Presentation Surfaces

`WindowSDL` translates the owning SDL window into a renderer-compatible `Surface` selected from the presenter's supported type flags:

| Platform | Surface identity |
|---|---|
| Windows | `HWND` / `HINSTANCE` |
| Linux Wayland | `wl_display` / `wl_surface` |
| Linux X11 | XCB connection and window |
| macOS | `CAMetalLayer` owned through an `SDL_MetalView` |

The surface is destroyed before the SDL window. `Window::CreateSurface()` is private presenter plumbing rather than a detached-renderer API.

## SDL Interoperability Boundary

`Window::GetNativeWindowHandle()` exposes an `HWND` on Windows and returns `nullptr` on the other SDL hosts. The public interface does not expose the owning `SDL_Window*`.

A detached cross-platform renderer therefore requires either an explicit SDK surface/SDL identity extension or application-specific discovery. Process-global `SDL_GetWindows()` enumeration may suffice under a strict single-window invariant, but it is not a durable identity contract and should not be generalized to multi-window hosts.

## Style, Flags, and Overlays

`<rex/ui/style.h>` and `<rex/ui/flags.h>` represent different layers:

- `style.h` defines visual values not represented by global `ImGuiStyle`, including achievement, toast, console, debug, and settings-overlay colors and metrics.
- `flags.h` declares presentation and backend CVars. It does not define style bits or window-creation flags.

`ReXApp::OnConfigureStyle(ImGuiStyle&, ui::Style&)` is the supported theming hook. Built-in overlay keybinds are F3 for diagnostics, backtick for the console, F4 for CVar settings, and F7 for achievements.

In SDK presentation mode, the graphics translation layer drives overlay composition. In [[Native Rendering]], the application supplies the draw context and chooses the correct point in its own presentation sequence.
