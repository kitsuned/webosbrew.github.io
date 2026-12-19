# Inspecting a Web App

Attach Chromium DevTools to a web app running on the TV.

## DevTools

Use the web inspector for the page and the Node inspector for a JavaScript service.
They are separate processes. A message printed by the service will never appear in the
page's console.

With [LG's CLI](/develop/guides/env-setup/) and a registered TV named `myTV`, choose
one of these [inspector commands](https://github.com/webos-tools/cli/blob/main/files/help/ares-inspect.help).
Substitute the installed app ID or the service ID from `services.json`.

```bash Web app
ares-launch -d myTV com.example.demo
ares-inspect com.example.demo -d myTV
```

```bash JS service
ares-inspect -s com.example.demo.service -d myTV
```

Follow the URL or instructions printed by the CLI. Keep the command running for the
session. For a web app, check `location.href` in the console to confirm the target.
To catch startup failures, enable **Preserve log** and reload the page with DevTools
open. Look for the first failed script request or syntax error.

### Other ways to connect to the page

On TVs that expose the web inspector on the local network, you have three choices:

1. Running `ares-inspect APPID` with [SDK set up](/develop/guides/env-setup)
2. Directly accessing `http://TV_IP:9998` from a browser (lists available pages without the CLI)
3. Adding `TV_IP:9998` as a "Remote Target" in `chrome://inspect` in Chromium-based
   browsers.

All these methods have some limitations on older webOS versions. For
example, using methods 1 and 2 on webOS 3.8:

* DevTools fails completely when opened in Chromium 96 (only top tab bar is
  rendered)
* "Console" is not scrollable and code cannot be injected when running in
  Firefox 94
* Works mostly fine in Midori 9.0 (WebKitGTK-based browser on Linux)

Option 3 works fine, but code execution in the "Console" tab does not work and the
preview window seems corrupted. This also may sometimes trigger a WAM crash for
unknown reasons.

### Chromium versions

Some of the issues encountered using DevTools on older webOS versions may be
resolved by using an older release of Chromium. Specifically, according to
[LG's App Debugging documentation](https://webostv.developer.lge.com/develop/getting-started/app-debugging),
the supported versions are:

* webOS 1&ndash;3: Chrome 38
* webOS 4&ndash;5: Chrome 68
* webOS 6+: latest version

These older browsers are for debugging only. Keep them isolated from personal browsing
and accounts. Use a current browser first.

The LG documentation links to these Chrome builds:

* Chrome 38
    * [Windows](https://commondatastorage.googleapis.com/chromium-browser-snapshots/index.html?prefix=Win/290006/)
      ([archived `chrome-win32.zip`](https://web.archive.org/web/20240107004449/https://www.googleapis.com/download/storage/v1/b/chromium-browser-snapshots/o/Win%2F290006%2Fchrome-win32.zip?generation=1408138291841000&alt=media))
    * [macOS](https://commondatastorage.googleapis.com/chromium-browser-snapshots/index.html?prefix=Mac/306948/)
      ([archived `chrome-mac.zip`](https://web.archive.org/web/20240107004731/https://www.googleapis.com/download/storage/v1/b/chromium-browser-snapshots/o/Mac%2F306948%2Fchrome-mac.zip?generation=1417744721002000&alt=media))
    * [Linux (64-bit)](https://commondatastorage.googleapis.com/chromium-browser-snapshots/index.html?prefix=Linux_x64/320008/)
      ([archived `chrome-linux.zip`](https://web.archive.org/web/20240107004029/https://www.googleapis.com/download/storage/v1/b/chromium-browser-snapshots/o/Linux_x64%2F320008%2Fchrome-linux.zip?generation=1426035118231000&alt=media))
* Chrome 68
    * [Windows](https://commondatastorage.googleapis.com/chromium-browser-snapshots/index.html?prefix=Win/561747/)
      ([archived `chrome-win32.zip`](https://web.archive.org/web/20240107003242/https://www.googleapis.com/download/storage/v1/b/chromium-browser-snapshots/o/Win%2F561747%2Fchrome-win32.zip?generation=1527218007950356&alt=media))
    * [macOS](https://commondatastorage.googleapis.com/chromium-browser-snapshots/index.html?prefix=Mac/561749/)
      ([archived `chrome-mac.zip`](https://web.archive.org/web/20240107004529/https://www.googleapis.com/download/storage/v1/b/chromium-browser-snapshots/o/Mac%2F561749%2Fchrome-mac.zip?generation=1527219878121130&alt=media))
    * [Linux (64-bit)](https://commondatastorage.googleapis.com/chromium-browser-snapshots/index.html?prefix=Linux_x64/561747/)

## Apps You Did Not Build

### Inspecting non-developer apps

Apps installed from the Content Store (generally found under `/media/cryptofs`)
are not inspectable by default. You can make an app inspectable by adding
`"inspectable":true` to its `appinfo.json`.

### Inspecting system apps

It is possible to inspect system apps (i.e., those found in
`/usr/palm/applications`) on port 9999. However, this is not enabled by
default. While creating the file `/var/luna/preferences/debug_system_apps`
should enable it, our current method of maintaining root access creates issues
that require additional workarounds.
