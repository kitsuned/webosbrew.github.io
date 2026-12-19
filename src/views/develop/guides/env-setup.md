# Environment Setup

Install and configure the necessary tools for development

## Prerequisites

### Your Computer

For web app development, you can use Linux, macOS, or Windows. For native app development, you need to use Linux or
macOS. If you want to use Windows, you can use [Windows Subsystem for Linux (WSL)](https://aka.ms/wsl).

### Your TV

For a first app use [Developer Mode](/devmode/). It needs an LG developer account
and a session you renew. A [system mod](/develop/guides/system-mods/) or a
[startup script](/develop/guides/startup-script/) has different requirements.

### A Shell on the TV

After installing LG's CLI, check the selected profile and register a TV once.
Use the address shown in Developer Mode, port `9922` and user `prisoner`.
Choose a name such as `myTV`. Enable **Key Server** on the TV before fetching
the key. Enter the passphrase shown on screen when asked.

```bash
ares-config --profile-details
ares-setup-device
ares-novacom --device myTV --getkey
ares-device --system-info --device myTV
ares-shell -d myTV
```

The first command should report `tv`. If you work on several webOS platforms,
select the TV profile with `ares-config --profile tv` before adding the device.
The last command opens an interactive shell. Use `exit` to return to the
computer. [LG's pairing guide](https://webostv.developer.lge.com/develop/getting-started/developer-mode-app)
covers the prompts.

## Command Line Tools

Web apps and native apps both need a way to build an IPK, install it on the TV and start
it. Pick one of the two suites below. They share one device list, so you can change your
mind later. Each project documents its own commands, so follow its docs rather than
anything here.

### ares-cli-rs

[ares-cli-rs](https://github.com/webosbrew/ares-cli-rs) is our Rust rewrite of the ares
CLI. It has fewer dependencies and runs faster. It ships `.deb` packages for amd64 and
arm64.

Install steps and command reference:
[ares-cli-rs docs](https://github.com/webosbrew/ares-cli-rs#readme).

### Official CLI

[`@webos-tools/cli`](https://github.com/webos-tools/cli) is the official CLI. It replaces
`@webosose/ares-cli`, which upstream no longer develops. It runs anywhere Node.js does.
Choose it when you need `ares-inspect`, which
[inspecting a web app](/develop/guides/inspect-web-app) relies on.

Install steps and command reference:
[@webos-tools/cli docs](https://github.com/webos-tools/cli#readme). LG also publishes
[CLI documentation for webOS TV](https://webostv.developer.lge.com/develop/tools/cli-introduction).

> [!IMPORTANT]
> Uninstall `@webosose/ares-cli` first if you have it. Both packages provide the same
> `ares-*` commands, so the two conflict.

## Setup for Web App Development

Follow the [webOS TV developer workflow](https://webostv.developer.lge.com/develop/getting-started/developer-workflow).

## Setup for Native App Development

We provide [unofficial native SDK](https://github.com/webosbrew/native-toolchain/) for webOS TV.

Download the prebuilt SDK for your OS and CPU architecture. Extract the archive to your preferred location.

```bash Linux x86_64
tar -zxf arm-webos-linux-gnueabi_sdk-buildroot-x86_64.tar.gz
```

```bash Linux aarch64
tar -zxf arm-webos-linux-gnueabi_sdk-buildroot-aarch64.tar.gz
```

```bash macOS arm64
tar -jxf arm-webos-linux-gnueabi_sdk-buildroot_darwin-arm64.tar.bz2
```

```bash macOS x86_64
tar -jxf arm-webos-linux-gnueabi_sdk-buildroot_darwin-x86_64.tar.bz2
```

After extracting the SDK, run `relocate-sdk.sh` to update the SDK path.

```bash Linux & macOS & WSL
/path/to/arm-webos-linux-gnueabi_sdk-buildroot/relocate-sdk.sh
```

On the computer, check the compiler and toolchain file before configuring a
project. Set `SDK` to the extracted directory, without a trailing `bin`.

```bash
export SDK=/path/to/arm-webos-linux-gnueabi_sdk-buildroot
"$SDK/bin/arm-webos-linux-gnueabi-gcc" -dumpmachine
test -f "$SDK/share/buildroot/toolchainfile.cmake" && echo "CMake toolchain found"
```

The compiler should report an ARM target even on an x86 computer. The archive
suffix identifies the machine running the compiler.

* Previous
  * [Introduction](/develop/guides)
* Next
  * [Development Workflow](/develop/guides/workflow)
