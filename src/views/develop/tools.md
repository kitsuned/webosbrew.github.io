# Tools

What we build for webOS development, and what each one is for.

[Environment Setup](/develop/guides/env-setup) covers installing the ones you need first.

## Which command takes which ID?

The commands below use [LG's CLI](https://github.com/webos-tools/cli/tree/main/files/help).
Run them on your computer. Replace `myTV` with the device name from the first row.

| Task | Command |
| --- | --- |
| Check saved names and addresses | `ares-setup-device --list` |
| Verify the TV answers | `ares-device --system-info -d myTV` |
| List installed apps | `ares-install --list -d myTV` |
| Install a local package | `ares-install -d myTV ./demo.ipk` |
| Start the installed app | `ares-launch -d myTV com.example.demo` |
| Inspect its page | `ares-inspect -d myTV com.example.demo` |
| Inspect a JS service | `ares-inspect -s com.example.demo.service -d myTV` |

A device name selects a connection. An app ID selects an installed app. A service ID
selects a process with its own console. Look up the last two in `appinfo.json` and
`services.json` respectively. The display title on the Home screen can differ from both.

## webOS Dev Manager

A desktop app for managing a TV in developer mode or a rooted TV. Installs apps, opens a
shell, and browses files, without a terminal. The easiest start on Windows, where native
development wants Linux or macOS.

Windows, macOS and Linux:
[dev-manager-desktop](https://github.com/webosbrew/dev-manager-desktop).

## ares-cli-rs

Our Rust rewrite of the ares CLI. Builds an IPK, installs it, launches it. Fewer
dependencies and faster than the official one, and it ships `.deb` packages for amd64 and
arm64.

[ares-cli-rs](https://github.com/webosbrew/ares-cli-rs). The official
[@webos-tools/cli](https://github.com/webos-tools/cli) covers more commands, including
`ares-inspect`. [Environment Setup](/develop/guides/env-setup#command-line-tools) compares
them.

## Native SDK

An unofficial prebuilt cross toolchain, so you can build native code for a TV without
assembling one. Linux and macOS only, and
[Environment Setup](/develop/guides/env-setup) covers WSL if you are on Windows.

[native-toolchain](https://github.com/webosbrew/native-toolchain).

## dev-toolbox-cli

Checks a build against symbol data taken from real firmware, so you catch a missing
library before a user does. It also writes the release manifest the app repository points
at.

| Command | Does |
| --- | --- |
| `webosbrew-elf-verify` | Reports missing libraries and symbols per firmware |
| `webosbrew-ipk-verify` | A whole IPK, and which releases it should run on. Native, web app and JS service |
| `webosbrew-gen-manifest` | Writes the release manifest from a built IPK |

The Debian packages have an extra `toolbox-` in their names. For example, installing
`webosbrew-toolbox-ipk-verify` provides the command `webosbrew-ipk-verify`.
`webosbrew-toolbox-fw-symbols` is the data package used by both verifiers.

[dev-toolbox-cli](https://github.com/webosbrew/dev-toolbox-cli). It feeds
[Can I Use](/develop/caniuse) on this site, and
[How to Submit](/develop/guides/publishing/how-to) shows where it sits in a release.
