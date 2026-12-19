# Vocabulary

The webOS names that turn up across these guides, and what each one actually is.

| Term | What it is |
| --- | --- |
| Jailer | The component that builds an app its own root filesystem and starts it inside. What the guides mean by the app sandbox, see [below](#jailer) |
| SAM | System and Application Manager, the webOS service that launches, stops and keeps track of apps. It can cache built-in apps' `appinfo.json` at boot, see [appinfo.json](/develop/guides/appinfo) |
| Luna bus | `luna-service2`, the IPC bus every webOS service answers on. Calling a Luna service is how an app asks the system for anything it cannot do itself |
| db8 | The webOS JSON database, reached as a Luna service rather than as a file, see [Filesystem](/develop/guides/filesystem) |
| IPK | The package file an app ships as. `ares-package` builds one, and the Homebrew Channel installs one |
| ares CLI | LG's SDK command line tools, `ares-package`, `ares-install` and `ares-launch` among them. [Our tools](/develop/tools) cover the same ground |
| Developer Mode | LG's own sideloading route, through the Developer Mode app and an LG account. No rooting involved, and the jail below is the one it runs your app in |
| Homebrew Channel | webosbrew's installer, and where a published app is installed from. It installs to the same place Developer Mode does |
| Elevation | Running outside the jail with root privileges, which the Homebrew Channel can do for an app or service on a rooted TV. A [startup script](/develop/guides/startup-script) is the case with no jail at all |
| Content Store | LG's own app store. Nothing you build with these guides goes there |
| `pool` | The field declaring the source availability of a package, `main` or `non-free`, see [Rules](/develop/guides/publishing/rules#honour-the-licence) |

## Three numbers on one TV

* **Software version** identifies a firmware build. A value like `03.30.60` is
  meaningful alongside a model or firmware family. Its first number does not tell
  you which JavaScript engine the TV runs.
* **webOS version** identifies the platform release, for example `8.3.0`.
  [Library Version](/develop/guides/library-version/) maps release families to
  codenames. Compare components numerically. Version 4.10 comes after 4.9.
* **Marketing name** is the label in LG's documentation. webOS 22, 23 and 24
  correspond to major versions 7, 8 and 9. Use the installed release when looking
  up a [web engine](/develop/guides/web-app/web-engine/).

The **OTA ID** names a firmware family. It can cover multiple retail models.
For examples of these fields side by side, see the
[firmware data](https://github.com/webosbrew/dev-toolbox-cli/tree/main/common/data).

Older releases also share a major number across two model years. The 2017
generation starts at 3.5 and the 2019 generation at 4.5. Keep the minor version
when reporting problems. The [OpenLGTV version FAQ](https://discord.com/channels/407937994037919756/1254457242313560126)
explains the split.

## Which ID goes where?

| Name | Example | Used by |
| --- | --- | --- |
| Device name | `myTV` | `ares-launch -d myTV` selects a saved connection |
| App ID | `com.example.demo` | `appinfo.json` and the launcher |
| Service ID | `com.example.demo.service` | `services.json` and Luna requests |
| Package file | `com.example.demo_1.0.0_all.ipk` | `ares-install` reads this file from the computer |

## Jailer

The jailer assembles your app a private root under `/var/palm/jail` before it starts.
Nothing is inherited. Its config names every directory to mount and every device node to
copy in, and the app gets that list and nothing else — no `/dev/mem`, no block devices, no
`/sys` beyond the few subtrees for input and networking.

The app runs as a non-root user whose access to anything comes from a fixed set of groups
(`video`, `audio`, `luna`, `compositor`, `crashd`, `se`), with `/media/developer` mounted
writable as its `HOME`, `/media/internal` read only, and the system directories it does map
in, `/bin`, `/lib` and `/usr/lib` among them, all read only. An app inside the jail is hard
to do lasting damage with, because the things worth breaking were never mounted.

That config is signed, and LG serves it from `developer.lge.com` per SDK version rather than
baking it into the firmware. It is why [Root Exploits](/rooting/exploits) records holes
closed by a *devmode jail config update* — a TV can be handed a tighter jail without a
firmware release, and several have been.

What the jail does not cover is code that runs outside it: a startup script, or a service explicitly
running with elevated privileges. That is the ground
[Rules](/develop/guides/publishing/rules#respect-the-hardware) covers.
