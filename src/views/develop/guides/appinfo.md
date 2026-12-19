# appinfo.json

The launcher reads this manifest to identify an app and find its entry point.
Put it in the directory you pass to `ares-package`, alongside the files it names.

## A packaged web app

This example assumes a local HTML page with no Luna calls and an 80 × 80 PNG icon.

```json
{
  "id": "com.example.demo",
  "version": "1.0.0",
  "vendor": "Example",
  "type": "web",
  "title": "First App",
  "main": "index.html",
  "icon": "icon.png",
  "requiredACG": []
}
```

* Keep the reverse DNS ID stable across updates. Changing the title does not
  change which ID you pass to `ares-launch`.
* Write all three version components. Check the packaged directory for the exact
  case of each path, especially when building on a case-insensitive filesystem.
* A [native homebrew app](/develop/guides/native-app/) uses `"type": "native"`
  and names the installed executable in `main`.

## Why the CLI warns about requiredACG

LG's [Access Control Group guide](https://webostv.developer.lge.com/develop/guides/acg-guide)
describes three stages. webOS TV 25 and earlier lack this mechanism. On TV 26
Re:New, declaring the field opts into enforcement. For TV 27 onwards, LG lists
the field as a Seller Lounge eligibility requirement. The Homebrew Channel
catalogue has its own [submission process](/develop/guides/publishing/).

An empty list suits an app with no Luna calls. Check the bundled service and
webOSTV.js helpers too. For example, LG lists additional groups for
`webOS.deviceInfo` in webOSTV.js 1.2.13 compared with 1.2.12. Recheck the
table when upgrading the library.

## Official documentation

* [webOS
  TV](https://webostv.developer.lge.com/develop/references/appinfo-json) ([archive.org](https://web.archive.org/web/20230608040557/https://webostv.developer.lge.com/develop/references/appinfo-json))
* [webOS OSE](https://www.webosose.org/docs/guides/development/configuration-files/appinfo-json/) ([archive.org](https://web.archive.org/web/20230510171556/https://www.webosose.org/docs/guides/development/configuration-files/appinfo-json/))

## Caching

SAM may cache the contents of `appinfo.json` at boot, and it is not possible to modify built-in apps before this occurs.
Therefore, if you want to modify `appinfo.json` for built-in apps, you will likely have to restart `sam` for changes to
take effect.

## Undocumented options

### `dialAppName` [string]

Default: none

Setting this option makes the application available for launch
via [DIAL Protocol](https://en.wikipedia.org/wiki/Discovery_and_Launch) (see:
`/usr/palm/services/com.webos.service.dial`)

YouTube and Netflix apps have some special handling, but they still can be
overriden by an unofficial app.

Official YouTube app has `"dialAppName": "youtube"`. Installed apps are ordered
lexicographically based on their IDs - when multiple apps declare the same
`dialAppName` the last one will be the one triggered via DIAL.

### `noSplashOnLaunch` [boolean]

Default: `false`

Disables app splashscreen.

### `spinnerOnLaunch` [boolean]

Default: `true`

Shows a spinner if splashscreen is disabled. Set this to `false` to disable any
app launch indication.

### `defaultWindowType` [string]

Default: `card`; supported: `favoriteshows`, `favorateshows`, `floating`,
`minimal`, `popup`, `screenSaver`, `showcase`

When set to `overlay` an (web) app will be rendered above existing application.
Make sure its `background-color` is set to `transparent`.

An `overlay` app is automatically closed when opening home screen.

### `tileSize` [string]

Default: `normal`

When set to `large` tile on home screen will be twice the width.

### `visible` [boolean]

Default: `true`

Settings this to `false` will hide an application from home screen. Application
is still launchable via `com.webos.applicationmanager` calls and its services
are callablae.

### `supportGIP` [boolean]

Default: `false`

Allows application to be registered using as an input application.

### `trustLevel` [string]

Default: `default`

This option determines application runtime mode. By default for user-installed
applications only `default` (default) and `netcast` values are supported.

WebApps running as `netcast` have some of their APIs limited:

* `window.PalmServiceBridge` is missing
* `window.PalmSystem.launchParams` equivalent is exposed on
  `window.launchParams` instead

### `inspectable` [boolean]

Default: `true` for Developer Mode apps; `false` otherwise

Allows this app to be debugged using Chrome DevTools (`chrome://inspect`). Connect on port 9998 for non-system apps.

### `useCORSWhitelist` [string]

Specifies the name of a JSON file containing a
[CORS](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing)
whitelist configuration. A matching signature file (with the same filename
followed by `.sig`) is required. The signature is Base64-encoded, with the
underlying binary data being 256 bytes long. The signature algorithm is
currently unknown.

### `cloudgame_active` [boolean]

Default: `false`

This option allows application to handle game controller input. Since webOS 8.3.0 (FW 03.30.60), game controller input
becomes recognized as navigation and volume control. For applications that handle game controller input, this causes
double input. Setting this option to `true` will disable this behavior.

### `useAllMouseButtons` [boolean]

Default: `false`

This option allows application to receive all mouse button events. Since webOS 25 (10.x), right mouse button click will
bring up a pop-up menu with BACK and HOME actions. Setting this option to `true` will disable this behavior.

### `useAllKeyboardKeys` [boolean]

Default: ???

Unknown yet. But might be interesting for applications that use keyboard input.

### `vendorExtensions` [object]

#### `vendorExtensions.userAgent` [string]

**Supported only in `netcast` mode**

This replaces `User-Agent` WebAppMgr browser uses. Certain dynamic replacements
are supported:

* `$browserName$` - `LG Browser`
* `$browserVersion$` - `8.00.00`
* `$platformName$` - `webOS.TV`
* `$platformVersion$` - `2016`, `2017`, ...
* `$chipSetName$` - `K3LP`, `M16`, `O20N`, ...
* `$firmwareVersion$` - `03.00.20`, ...
* `$modelName$` - `OLED48C14LB`, ...
* `$networkMode$` - `wireless`/`wired`

#### `vendorExtensions.allowCrossDomain` [boolean]

**Supported only in `netcast` mode**; default: `false`

Disables HTTP CORS request validation.
