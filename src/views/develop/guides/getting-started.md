# Getting Started

Build an app that you can recognise on the Home screen. The first run checks
the whole path from your computer to the TV before you add a framework or a server.

## Prepare a target

Follow [Environment Setup](/develop/guides/env-setup/) and choose LG's CLI for
this example. Enable [Developer Mode](/devmode/) and register the TV. Substitute
the name you chose for `myTV` below.

```bash
ares-setup-device --list
ares-device --system-info -d myTV
```

If the second command fails, check pairing before building. Listing a saved name
alone only verifies the local configuration.

## Build and install

Use the [basic template](https://webostv.developer.lge.com/develop/getting-started/build-your-first-web-app)
and give it a unique ID. This example sets the version to `1.0.0`.

```bash
ares-generate -t basic -p "id=com.example.demo" -p "version=1.0.0" -p "title=First App" ./demo
```

Open `demo/index.html` and change the visible text so you can recognise this build.
For a first run with no Luna calls, remove the sample `webOS.service.request`
script if present. In that case you can declare `"requiredACG": []` in the
manifest. [LG's ACG guide](https://webostv.developer.lge.com/develop/guides/acg-guide)
explains the packager's warning and which calls require permissions.

After editing, check the ID and version in [appinfo.json](/develop/guides/appinfo/).
Use the file name printed by the packager for the install command.

```bash
ares-package ./demo
ares-install -d myTV ./com.example.demo_1.0.0_all.ipk
ares-launch -d myTV com.example.demo
ares-inspect com.example.demo -d myTV
```

Follow the inspector URL and look for the text you changed in the page. A blank
screen with a running process is a reason to check the console and the
[web engine](/develop/guides/web-app/web-engine/).

* Next
    * [Web app development](/develop/guides/web-app/)
    * [Build a native app](/develop/guides/native-app/)
