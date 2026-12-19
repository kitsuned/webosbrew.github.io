# Library Version

The system libraries on a TV differ per webOS release. An app built against a newer
library fails to start on an older TV.

## Check What a Release Ships

[Can I Use](/develop/caniuse) lists the version of each tracked library per webOS
release. The site builds that table from the firmware symbol data in
[dev-toolbox-cli](https://github.com/webosbrew/dev-toolbox-cli), so it reports what the
firmware really contains.

These libraries are tracked today:

| Area | Libraries |
| --- | --- |
| C and C++ runtime | libstdc++6 |
| Media | FFmpeg, NDL DirectMedia, libndl-directmedia2 |
| Network and TLS | libcurl, OpenSSL (libssl and libcrypto) |
| JSON | json-c, pbnjson |
| Qt 5 | Core, Gui, Network, Multimedia, Qml, Quick |
| SDL2 | SDL2, SDL2-image, SDL2-mixer, SDL2-net, SDL2-ttf |
| LG native API | lgncapi |

## webOS Release Codenames

The firmware data keys every release by codename, not by number. You meet these names in
the Can I Use data and in the feature files.

| Codename | webOS |
| --- | --- |
| `afro` | 1.x |
| `beehive` | 2.x |
| `dreadlocks` | 3.0~3.4 |
| `dreadlocks2` | 3.5~3.9 |
| `goldilocks` | 4.0~4.4 |
| `goldilocks2` | 4.5~4.10 |
| `jhericurl` | 5.x |
| `kisscurl` | 6.x |
| `mullet` | 7.x, sold as webOS 22 |
| `number1` | 8.x, sold as webOS 23 |
| `ombre` | 9.x, sold as webOS 24 |
| `ponytail` | 10.x, sold as webOS 25 |
| `queue` | 11.x, sold as webOS 26 |

## Add a Library to Can I Use

Add a YAML file under `src/views/develop/caniuse/features/`. `name` and `tags` are
required. Match the library by SONAME with `library`, or by package name with `package`.

```yaml SDL2
name: SDL2
documentation: https://wiki.libsdl.org/SDL2/FrontPage
library: libSDL2-2.0.so.0
version_override:
  beehive: 2.0.2
  dreadlocks: 2.0.2
tags:
  - sdl2
```

Use `version_override` when the symbol data reports the wrong version, or no version at
all. Key it by codename, or use `default` for every release you did not name. Set a
codename to `null` to mark the library as missing on that release.

`src/views/develop/caniuse/schemas/feature.schema.json` holds the full field list.

## Bundle a Library with the App

Suppose your executable is `myapp` and you build a shared library named `helper`.
Install both into the directory that becomes the app root. Keep the library in
`lib/` and set the search path on the installed executable.

```cmake
target_link_libraries(myapp PRIVATE helper)
set_target_properties(myapp PROPERTIES INSTALL_RPATH "$ORIGIN/lib")
install(TARGETS myapp RUNTIME DESTINATION .)
install(TARGETS helper LIBRARY DESTINATION lib)
```

[CMake changes the search path at install time](https://cmake.org/cmake/help/latest/prop_tgt/INSTALL_RPATH.html).
Inspect the staged copy. With a build directory called `build-tv`, run this from
the project root.

```bash
cmake --install build-tv --prefix "$PWD/stage"
readelf -d stage/myapp
readelf -d stage/lib/libhelper.so
```

Check `NEEDED` for the library name and `RPATH` or `RUNPATH` for the literal
`$ORIGIN/lib`. The [dynamic loader](https://man7.org/linux/man-pages/man8/ld.so.8.html)
expands `$ORIGIN` to the directory of the object containing the entry.
`RUNPATH` covers direct dependencies. If `helper` needs another bundled library
beside it, give `helper` its own `$ORIGIN` search path.

## Troubleshooting

### The App Exits Immediately

Check the installed file name against `main` in `appinfo.json`, then check
`readelf -h stage/myapp` for the target architecture. A desktop build can have
the right name and the wrong machine type. Compare every `NEEDED` entry with
the names actually packaged or available on the target. A library named
`libhelper.so.2` cannot be assumed to provide the ABI of `libhelper.so.1`.

### Missing Symbol at Startup

A matching SONAME does not guarantee every function is present. For example,
[SDL_ComposeCustomBlendMode](https://wiki.libsdl.org/SDL2/SDL_ComposeCustomBlendMode)
arrived in SDL 2.0.6. An older SDL2 can satisfy the library name and still lack
that function. Check the caller and the candidate provider.

```bash
readelf --dyn-syms --wide stage/myapp | grep SDL_ComposeCustomBlendMode
webosbrew-elf-verify --executables stage/myapp
```

`UND` means the object expects another library to supply the symbol. A lazily
bound call can fail the first time a particular effect is drawn. Check the
[LVGL compositor](https://github.com/lvgl/lvgl/blob/205a85b5d6ac26fb6014ebcdcebc7ab178e18f23/src/draw/sdl/lv_draw_sdl_composite.c)
for an example. Use a compatible implementation or avoid that code path on
releases where the symbol is missing. Verify the final IPK as well.
