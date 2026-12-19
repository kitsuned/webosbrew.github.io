# Web development

A packaged web app loads its HTML, CSS and JavaScript from the installed IPK.
Start with [LG's basic template](https://webostv.developer.lge.com/develop/getting-started/build-your-first-web-app)
and check the [engine on the oldest release you support](/develop/guides/web-app/web-engine/).

## Build a menu that works without a pointer

Replace `index.html` in the basic template with this small page. It uses two real
buttons so both pointer clicks and keyboard activation reach the same handler.

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>First App</title>
  <style>
    body { background: #171923; color: white; padding: 8%; font: 32px sans-serif; }
    button { font: inherit; margin: 12px; padding: 16px 32px; }
    button:focus { outline: 6px solid #ffc857; }
  </style>
</head>
<body>
  <button>Library</button>
  <button>Settings</button>
  <p id="status">Choose a section</p>
  <script>
    var items = document.getElementsByTagName("button");
    function activate() {
      this.focus();
      document.getElementById("status").textContent = this.textContent;
    }
    items[0].onclick = items[1].onclick = activate;
    document.addEventListener("keydown", function (event) {
      if (event.keyCode === 37 || event.keyCode === 39) {
        event.preventDefault();
        items[event.keyCode === 37 ? 0 : 1].focus();
      }
    });
    items[0].focus();
  </script>
</body>
</html>
```

Launch the app without moving the remote. Right should focus **Settings** and
OK should change the text below it. Click **Library** with the pointer and switch
back to arrows. The click explicitly moves focus, so the highlight stays useful
when the pointer disappears. Let the focused button handle Enter. Calling
`click()` again in the key handler can activate it twice.

[LG's remote guide](https://webostv.developer.lge.com/develop/guides/magic-remote)
lists the key codes and how pointer mode changes to five-way navigation. If a
key appears to be lost, inspect `document.activeElement` and log the key before
the application handles it. Check the [web inspector](/develop/guides/inspect-web-app/)
on the installed app.

## Undocumented features

### Input/TV embedding

Web apps can embed connected external input sources in their DOM:

```html HTML
<video autoplay style="width:50%;height:50%">
  <source type="service/webos-external" src="ext://hdmi:1"></source>
</video>
```

Supported
sources: `ext://hdmi:1`, `ext://hdmi:2`, `ext://hdmi:3`, `ext://hdmi:4`, `ext://comp:1`, `ext://av:1`, `ext://av:2`.
Additionally, a TV stream can be embedded with `src="tv://"` and `type="service/webos-broadcast"`

It seems like only a single external input can be displayed at the same time
(though this may be hardware-dependent).

This also partially works in the system browser (content is cut off whenever the
status bar is visible), but one probably should not rely on this.

### Userscripts in apps

JavaScript present
in [`webOSUserScripts/userScript.js`](https://github.com/webosose/wam/blob/f7c68dbeb744e8af66e4a83507b3d429dd692b2f/src/core/WebAppManagerConfig.cpp#L71-L73)
will
be [loaded as a userscript](https://github.com/webosose/wam/blob/f7c68dbeb744e8af66e4a83507b3d429dd692b2f/src/core/WebPageBase.cpp#L476-L486)
in app webviews / frames, including frames in origins outside of app root.

Example application that uses this:
[webosbrew/youtube-webos](https://github.com/webosbrew/youtube-webos)

Inspecting a running app, including ones you did not build, is covered in
[Inspecting a Web App](/develop/guides/inspect-web-app).
