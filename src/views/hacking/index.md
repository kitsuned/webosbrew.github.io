# Hacking

Start by identifying the platform behind a report. A retail model, a firmware
build, a board marking and a webOS release answer different questions.

## Reading firmware references

Use [Vocabulary](/develop/guides/vocabulary/) to separate the software number
from the webOS release and [Library Version](/develop/guides/library-version/)
to match a release to its codename. [Can I Use](/develop/caniuse/) lists packages
and symbols from firmware images. A library can exist in the image while a
[jail](/develop/guides/vocabulary/#jailer) restricts the resources it needs.

The [low-level storage table](/hacking/low-level-storage/) records field names and
example values. Treat examples as observations about one configuration. A field
named for a display feature does not establish that the panel supports it.

## Reading board references

The [video output table](/hacking/main-board/video-output/) distinguishes panel
interfaces and lists regional part numbers. Check the screen size and exact board
revision alongside the series. Even models in one series can use different
interfaces.

> [!CAUTION]
> Internal power circuits can cause fatal electric shock. Leave internal work to
> qualified personnel. A pin count alone cannot identify a [power connector](/hacking/main-board/power-supply/)
> or establish its voltage. Follow [LG's safety instructions](https://www.lg.com/dz/support/products/documents/MFL72142010_00_S_250110a_ENG.PDF#page=2).

For ordinary application debugging, start with the
[developer guides](/develop/guides/).
