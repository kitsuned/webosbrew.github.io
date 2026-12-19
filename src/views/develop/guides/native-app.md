# Develop Native GUI Application

Build a small SDL2 and LVGL app with the [native SDK](/develop/guides/env-setup/).
The first milestone is a package that opens a window and draws a label.

## Get the template

Make a copy of [template-native-gui-app](https://github.com/webosbrew/template-native-gui-app)
and clone it. Run the following in the project directory.

```bash
git submodule update --init
```

If Git says `No url found for submodule path 'third_party/lvgl'`, check
[`.gitmodules`](https://github.com/webosbrew/template-native-gui-app/blob/b211c67c648f37e9c9a76bfa212178aef75357e0/.gitmodules).
In that revision the path uses Windows separators. Edit just the `path` line to read
`path = third_party/lvgl` and repeat the command. Keep the pinned LVGL revision.
The display driver uses the API from that revision.

## Configure and build

Set `SDK` to the directory where you ran `relocate-sdk.sh`. You also need CMake, Make
and `ares-package` on your path.

```bash
export SDK=/path/to/arm-webos-linux-gnueabi_sdk-buildroot
export CROSS_COMPILE=arm-webos-linux-gnueabi-
cmake -S . -B build-tv \
  -DCMAKE_TOOLCHAIN_FILE="$SDK/share/buildroot/toolchainfile.cmake" \
  -DCMAKE_BUILD_TYPE=Debug
cmake --build build-tv --parallel 4
cmake --build build-tv --target myapp-package
ls build-tv/*.ipk
```

The [toolchain file](https://github.com/webosbrew/native-toolchain#cmake) selects
the compiler. The template's [CMakeLists.txt](https://github.com/webosbrew/template-native-gui-app/blob/b211c67c648f37e9c9a76bfa212178aef75357e0/CMakeLists.txt)
checks `CROSS_COMPILE` separately to decide whether to create the packaging target.
If `myapp` builds but `myapp-package` is missing, check the trailing dash and run
the configure step again. Keep desktop builds in a different directory.

## Check the package

CPack prints the name of a JSON file. The file to install ends in `.ipk`.
[AresPackage.cmake](https://github.com/webosbrew/template-native-gui-app/blob/b211c67c648f37e9c9a76bfa212178aef75357e0/AresPackage.cmake)
runs `ares-package` on the staged files, so look above the CPack summary for
packaging errors if the IPK is missing.

Install through [Development Workflow](/develop/guides/workflow/). With the template
unchanged, launch `com.mycompany.myapp` and look for **Hello, world!**.
Before distributing a build, choose your own ID in [appinfo.json](/develop/guides/appinfo/).
Keep `main` equal to the installed executable name, currently `myapp`.

Before targeting older releases, run `webosbrew-ipk-verify --details` with the IPK
path. The pinned LVGL renderer uses `SDL_ComposeCustomBlendMode`. Check the
[SDL version and symbol](/develop/guides/library-version/) even if the package
builds cleanly.

## Where to go next

* Drawing and windows: [UI](/develop/guides/native/ui),
  [Wayland](/develop/guides/wayland)
* Input: [TV Remote](/develop/guides/native/remote),
  [Gamepad](/develop/guides/native/gamepad)
* Playing audio and video: [Media](/develop/guides/native/media)
* What the TV already carries, and what you have to ship yourself:
  [Library Version](/develop/guides/library-version)
* Debugging: [GDB](/develop/guides/gdb)
* Getting it to users: [Development Workflow](/develop/guides/workflow)
