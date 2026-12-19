# Native App Development

Start with what needs to run on the TV. A catalogue and a video element fit a
[web app](/develop/guides/web-app/). A game loop, an existing engine or a custom
streaming protocol can justify a native executable.

| You need | Native option |
| --- | --- |
| **UDP, or a raw TCP socket** | Use the [socket API](/develop/guides/native/net/) directly |
| **Low latency audio and video** | Feed encoded packets through [NDL DirectMedia](/develop/guides/native/media/) |
| **OpenGL ES** | Real time rendering for a game or an emulator |
| **Tight loops, or control over memory** | A decoder, an emulator core, anything measured in frames |
| **An existing C or C++ codebase** | Porting beats rewriting |

[Moonlight](https://github.com/mariotaku/moonlight-tv) is the first three at once. It
streams over UDP, decodes through the low level media API, and draws with SDL2.
[Chocolate Doom](https://github.com/webosbrew/chocolate-doom) is the fifth: an SDL2 game
that ported over largely unchanged.

[Punktfunk](https://github.com/dyptan-io/punktfunk-webos) is another game streaming client,
and it is written in Rust. Native does not have to mean C or C++. It is on the
[homebrew repository](https://repo.webosbrew.org/apps/io.dyptan.punktfunk.webos/), and
needs webOS 5 or newer.

## Start with one frame

Build the [native template](/develop/guides/native-app/) before moving the rest of the
project across. Change its label and verify that the installed app displays the new
text. That exercises the compiler, the package, the launcher and window creation.

Then bring up one part at a time.

1. Keep file parsing, protocol code and game logic in a desktop build you can debug.
2. Connect [the window and renderer](/develop/guides/native/ui/) and make one menu
   work with the [TV remote](/develop/guides/native/remote/). Include a way back.
3. For streaming, play a known local sample before adding [network discovery](/develop/guides/native/net/).
   This separates a [decoder problem](/develop/guides/native/media/) from a missing host.
4. Check the [libraries](/develop/guides/library-version/) required by the executable
   and every plugin before promising support for an older release.

A native package installed through Developer Mode runs in the
[jail](/develop/guides/vocabulary#jailer). Moving a function from JavaScript to C++
does not give it permission to change system files.

* Next
    * [Build the native template](/develop/guides/native-app/)
    * [Native UI](/develop/guides/native/ui/)
