# Introduction

Use our tools and guides to develop homebrew apps, games and mods.

## Pick a first project

| Goal | Start here | First thing to verify |
| --- | --- | --- |
| A catalogue or settings screen | [First web app](/develop/guides/getting-started/) | Install a page and open its [console](/develop/guides/inspect-web-app/) |
| A game or an existing C/C++ program | [Native template](/develop/guides/native-app/) | Draw a label and handle [Back](/develop/guides/native/remote/) |
| A video player | [Media Basics](/develop/guides/media-basics/) | Separate stream support from window placement |
| A startup action | [With Root](/develop/guides/with-root/) | Decide how to disable it and undo the change |

[Environment Setup](/develop/guides/env-setup/) covers the computer and TV.
[Development Workflow](/develop/guides/workflow/) takes a build through packaging,
installation and compatibility checks. Keep the oldest release you intend to support
in mind when choosing a runtime.

## Showcases

### Kodi

![Kodi](../../../img/screenshots/kodi-recently-added.jpg)

[Kodi](https://kodi.tv/) has been ported to webOS by the community. It utilizes native media APIs to provide
hardware-accelerated video
playback.

### Moonlight

![Moonlight](../../../img/screenshots/moonlight.png)

[Moonlight](https://github.com/mariotaku/moonlight-tv) is one of the first native homebrew apps built for webOS. With
low-level media APIs like NDL DirectMedia,
it provides low-latency game streaming from a PC. It also uses SDL2 for rendering and input handling.

* Next
    * [Environment Setup](/develop/guides/env-setup)
