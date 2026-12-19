# Startup Script

A startup script runs when the TV boots, outside any app sandbox. It needs a rooted
TV. See [Rooting](/rooting) first.

It is also how a [system mod](/develop/guides/system-mods) survives a reboot, since a
mount does not.

## Where Startup Scripts Go

`/var/lib/webosbrew/init.d`. Executable scripts there are run at startup by `run-parts`,
in sorted order.

Two rules that bite:

* A filename may only contain `a-zA-Z0-9-_`. Anything else and `run-parts` skips it
  without a word.
* The directory is not guaranteed to exist. Some root exploits never created it, RootMyTV
  v1 among them. Make it before you use it.

## Symlink, Do Not Copy

If your app ships the script, put a **symlink** in `init.d` pointing back into the app
directory. Copy it and the script stays behind when the user removes your app, still
running at every boot.

Name the link with a two digit prefix for ordering, then something identifying you.

```bash
mkdir -p /var/lib/webosbrew/init.d && ln -sf /media/developer/apps/usr/palm/applications/your.app.id/our-startup-script.sh /var/lib/webosbrew/init.d/50-yourappid
```

Removing it is the mirror image:

```bash
unlink /var/lib/webosbrew/init.d/50-yourappid
```

Check for an existing link before removal. A dangling symlink can still exist after
the app is gone. [custom-screensaver](https://github.com/webosbrew/custom-screensaver/blob/31b95ab228d1fb0574406553f47f975f251723d3/frontend/views/MainPanel.js#L92-L96)
shows an app wiring this to its own install and remove.

## Write a Script

The script custom-screensaver ships is a good shape to copy. It mounts one QML file over
the launcher's, and does nothing else.

```bash apply.sh
#!/bin/sh

set -e

MOUNT_TARGET="/usr/palm/applications/com.webos.app.screensaver/qml/main.qml"
QML_PATH="$(dirname "$(realpath "$0")")/screensaver-main.qml"

if [ ! -f "$MOUNT_TARGET" ]; then
    echo "[-] Target file does not exist: $MOUNT_TARGET" >&2
    exit 1
fi

if ! findmnt "$MOUNT_TARGET"; then
    mount --bind "$QML_PATH" "$MOUNT_TARGET"
    echo "[+] Enabled successfully" >&2
else
    echo "[~] Enabled already" >&2
fi
```

Four things in there are worth copying:

* **Find your own files through `realpath "$0"`.** The script runs from a symlink in
  `init.d`, so `$0` is that link. Resolve it to reach the assets next to the real script.
* **Check before you act.** `findmnt` tells you the mount is already there, so running
  twice is harmless. Your script will run again.
* **Give up if the target is missing.** A file that existed on one webOS release may not
  on the next. Fail with a message rather than mounting over nothing.
* **Write to stderr.** Say what you did and why you stopped. Nothing captures it on its
  own, so pair it with the redirect below, and it becomes the only account you get.

## Read the Output

There is no log. The Homebrew Channel starts the whole chain with
`nohup sh /var/lib/webosbrew/startup.sh &` and then runs your script with
`run-parts /var/lib/webosbrew/init.d`. Neither captures anything. Your script inherits
whatever stdout and stderr early boot happened to hand it, and nothing is keeping them.

So redirect the output yourself. Place the redirect just after the shebang.

```bash
exec >/var/lib/webosbrew/myscript.log 2>&1
```

This keeps only the latest run. Rotate the file first if you need the previous boot.

Use `/var/lib/webosbrew/` rather than `/tmp` if you want to compare one boot against the
last. `/tmp` is writable too, and cleared on every boot, which loses the log of the boot
that went wrong.

## Troubleshooting

### Failsafe Mode

A script that hangs or crashes the TV would do it again on every boot, and enough bad boots
can cost you Developer Mode. The Homebrew Channel guards against that on your behalf.

Before it runs anything it writes `/var/luna/preferences/webosbrew_failsafe` and syncs it to
disk. Ten seconds after your scripts finish, it deletes the flag. A TV that goes down in
between comes back up with the flag still sitting there.

On that next boot the Homebrew Channel skips the whole chain. No elevation, no `run-parts`,
so none of your scripts run. It instead starts a telnet server with a root shell, shows a
toast saying failsafe mode is on, clears the flag after 15 seconds, and offers you a reboot.

Because the flag is cleared during the failsafe boot, the boot after it is normal again. You
get exactly one boot to put things right.

> [!WARNING]
> That emergency telnet server runs `/bin/sh` with no login. While it is up, anyone on your
> network has root on the TV. Fix the script and reboot, rather than leaving the TV sitting
> in failsafe.

### Failsafe after a quick reboot

The [startup sequence](https://github.com/webosbrew/webos-homebrew-channel/blob/main/services/startup.sh)
starts its ten-second wait **after** `run-parts` returns. It may start well after
the picture appears. Restarting immediately to test a second change can leave the
marker behind even if the first change worked.

The [OpenLGTV failsafe FAQ](https://discord.com/channels/407937994037919756/1254454110204465152/1254454110204465152)
gives an example. If the script starts 30 seconds into boot and hooks take 5 seconds,
the marker can still be present 44 seconds into boot. Those are example timings.
A hook that waits indefinitely for a network connection can hold the marker much
longer. Give each wait a timeout and log when the hook starts and finishes.

### The Script Never Runs

Check the entry without running the entire startup sequence.

```bash
hook=/var/lib/webosbrew/init.d/50-yourappid
ls -l "$hook"
test -x "$hook" && echo executable
readlink "$hook"
```

A name like `50-yourappid.sh` contains a dot and can be skipped even when its
target is executable. The target itself can end in `.sh`. Check the first line
for a valid interpreter and use Unix line endings. If none of the hooks ran,
check for a failsafe notification before changing individual permissions.
