# Web Engine

Choose a build target for the oldest **installed app runtime** you support. On webOS 1
and 2 the browser and the app can give different answers on the very same TV.

| webOS | Web app engine listed by LG |
| --- | --- |
| 1.x | WebKit 537.41 |
| 2.x | WebKit 538.2 |
| 3.x | Chromium 38 |
| 4.x | Chromium 53 |
| 5.x | Chromium 68 |
| 6.x | Chromium 79 |
| 7 (22) | Chromium 87 |
| 8 (23) | Chromium 94 |
| 9 (24) | Chromium 108 |
| 10 (25) | Chromium 120 |
| 11 (26) | Chromium 132 |

[LG's engine table](https://webostv.developer.lge.com/develop/specifications/web-api-and-web-engine)
lists Chromium 26 and 34 for the browser apps on webOS 1 and 2 respectively. To see the
runtime of your package, open [DevTools](/develop/guides/inspect-web-app/) on the
installed app and check `navigator.userAgent`. Compare the platform version with
[Can I Use](/develop/caniuse?q=web%20engine).

### When the firmware report disagrees

The [toolbox detector](https://github.com/webosbrew/dev-toolbox-cli/blob/main/common/fw/src/runtime.rs)
looks for Chromium packages before WebKit. An early firmware image can contain both.
Even the version schemes can differ. The
[webOS 2.2.3 package list](https://github.com/webosbrew/dev-toolbox-cli/blob/main/common/data/04.06.75.01-HE_DTV_W15M_AFAAABAA/packages.json)
labels `webkit-starfish` as 537.41 while LG lists 538.2 for webOS 2 apps.
A package inventory establishes what shipped. To decide whether a feature works,
exercise it in the installed app.

## Chromium 38 Is the Line

For webOS 3 and earlier, ES5 is a conservative output target. An arrow function in one
dependency can stop the entire script from parsing. A check inside that script cannot
report the problem because execution never starts.

## Choosing a Build Target

Check three things separately.

* **Syntax.** Transpile dependencies as well as application code. Inspect the emitted
  entry point, runtime and lazy chunks. A bundler can introduce syntax after Babel runs.
* **APIs.** Transpiling `async` functions does not supply a missing `Promise` or `fetch`.
  Check the APIs your app uses and load any required polyfills before the entry point.
* **Loading.** If your only entry point uses `type="module"`, an engine without module
  support can skip it entirely. Give older engines a classic script they can run.

## Diagnose a blank screen

Put a small classic script before the first bundle in the packaged HTML.

```html
<script>
  window.onerror = function (message, file, line) {
    console.log(message, file, line);
  };
  console.log("before bundle", navigator.userAgent, typeof window.fetch);
</script>
```

Reload with the inspector attached. If the first message appears, check the Network
panel for the bundle and the console for its first error. A syntax error points to
the emitted file. A missing function points to an API or load order. If even the first
message is missing, verify the `main` path in [appinfo.json](/develop/guides/appinfo/)
and check whether the page's content security policy permits inline scripts.
