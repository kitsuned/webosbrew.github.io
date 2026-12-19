# NVM

NVM means non-volatile memory. In older webOS documentation it refers to persistent
board settings, including a debug setting on some early platforms.

> [!CAUTION]
> Opening a TV exposes dangerous voltages and carries a risk of fatal electric
> shock. Leave internal work to qualified service personnel. See
> [LG's safety instructions](https://www.lg.com/dz/support/products/documents/MFL72142010_00_S_250110a_ENG.PDF#page=2).

## Three different meanings of debug

| Term | What it describes |
| --- | --- |
| Developer Mode | LG's app installation and testing session |
| Web Inspector | A debugging connection to a running web app |
| NVM debug mode | A board-level setting discussed in the history of early webOS platforms |

The [historical entry](/rooting/exploits/#nvm-debug-mode) covers pre-webOS 4
platforms. A matching retail series or a similar looking main board does not
establish that two boards store the same settings. Writing another board's data
can leave a TV unable to start.

For app development, use [Developer Mode](/devmode/) and the
[web inspector](/develop/guides/inspect-web-app/). Neither requires opening the TV.
