# UI

A native app draws its own interface. System apps use Qt, but the Qt version changes
between releases, and SDL2 reaches further back. Check [Can I Use](/develop/caniuse)
before you pick one.

## Choose a Toolkit

### SDL2, plus a GUI library

SDL2 is low level. It hands you a window, input and a renderer, and stops there. No
widgets, no layout, no focus handling. That is the trade for reaching back to webOS 1 and
for porting anything that already speaks SDL.

Draw the interface with a library on top:

| Library | Style |
| --- | --- |
| [LVGL](https://lvgl.io/) | Retained widgets, built for embedded screens |
| [Dear ImGui](https://github.com/ocornut/imgui) | Immediate mode, quick to wire up |
| [Nuklear](https://github.com/Immediate-Mode-UI/Nuklear) | Immediate mode, single header, no dependencies |

LVGL is the one with mileage here. [moonlight-tv](https://github.com/mariotaku/moonlight-tv)
and [ihsplay](https://github.com/mariotaku/ihsplay) both build their interface that way.

### Qt

Widgets and QML without assembling anything, and what the system apps themselves use. The
version moves between releases though, so it does not reach as far back as SDL2.

## Draw the Interface

### Create a Window

The [native template](https://github.com/webosbrew/template-native-gui-app/blob/master/src/myapp.c)
opens a fullscreen window, creates a renderer and gives LVGL a draw buffer. Keep the
event pump and LVGL timer handler running even while a menu is idle. Move slow network
requests out of that loop so the viewer can still press Back.

### Scale for a TV Screen

Pick a design size and keep layout, drawing and hit testing in the same coordinate
system. With an SDL renderer, a logical size lets SDL scale drawing and map pointer
events back to the design coordinates.

```c
if (SDL_RenderSetLogicalSize(renderer, 1280, 720) < 0) {
    SDL_Log("Logical size failed: %s", SDL_GetError());
}
```

With this [SDL setting](https://wiki.libsdl.org/SDL2/SDL_RenderSetLogicalSize),
a button at the centre is still at (640, 360) in your layout. Scaling a mouse event
again moves the hit area away from the button. If your GUI toolkit already handles
the conversion, let it own scaling instead. See [Wayland](/develop/guides/wayland/)
for the difference between window and drawable size.

### Fonts

Bundle a font licensed for redistribution and keep its licence with the package.
For LVGL's bitmap fonts, include the character ranges for translated labels as well
as digits, punctuation and icons. A label that works in English can turn into boxes
as soon as the viewer changes language. Check accented names and a long title in a
focused row, where a border can eat into the text.

### Focus and Navigation

Give the first enabled control visible focus on entry. Draw focus separately from
hover. A pointer can disappear while a menu stays open. Move focus to the clicked
item so the next arrow starts there. When a dialog closes, return focus to the
control that opened it, or to the nearest surviving row if it was deleted.

Try the whole menu using only arrows, OK and Back. Then repeat with a pointer and
switch back to arrows halfway through. [TV Remote](/develop/guides/native/remote/)
covers the events behind that transition.
