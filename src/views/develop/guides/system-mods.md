# System Mods

A system mod changes webOS itself instead of adding a separate app. It does not edit
system files in place, because it cannot. It mounts its own copy over the original, and a
[startup script](/develop/guides/startup-script) redoes that on every boot.

Bind mounting your own QML files over the launcher, for one, changes the layout of the
home screen.

Mods need a rooted TV. See [Rooting](/rooting) first.

## Why You Cannot Just Edit the File

Most of the webOS filesystem is read only, and the read only partitions are **signed
squashfs images**. You cannot remount them read write the way you might on Android. So a
change has to be applied at run time, over the top.

> [!WARNING]
> Do not go hunting for a way to write to those partitions anyway. You risk bricking the
> TV, and a bricked TV is not something homebrew can undo. Read the
> [warnings](https://rootmy.tv/warning) first.
>
> Everything below leaves the original untouched, which is the point of doing it this way.

## Mount Over the Original

### Replace One File

A file bind mount replaces the view of one file for processes that open the path
after the mount. A program that already loaded its configuration may keep using the
old data. Try a temporary file before changing a running app.

```bash
demo=$(mktemp -d) || exit 1
echo original > "$demo/label"
echo preview > "$demo/new-label"
mount --bind "$demo/new-label" "$demo/label" && cat "$demo/label"
```

Unmount with `umount "$demo/label"` before starting the directory example.

### Replace a Whole Directory

A directory bind mount hides every existing entry at the target. Try this in a
temporary directory before considering a real application directory. Use a fresh
directory so the example only touches its own files.

```bash
demo=$(mktemp -d) || exit 1
mkdir "$demo/original" "$demo/replacement"
echo original > "$demo/original/label"
echo preview > "$demo/replacement/label"
mount --bind "$demo/replacement" "$demo/original"
cat "$demo/original/label"
umount "$demo/original"
cat "$demo/original/label"
```

You should see `preview`, then `original`. If the first read still says
`original`, check the error from `mount`. The [custom screensaver](https://github.com/webosbrew/custom-screensaver/blob/main/assets/apply.sh)
uses a file mount, which leaves adjacent resources alone.

### Add Files to a Directory

If a mod needs its own images, keep them in the app directory and refer to them
from the replacement file where possible. Replacing a whole resource directory
with a copy from an earlier release also hides files added by a firmware update.

### Make a Directory Writable

For changes that belong to your app, use a separate writable
[data directory](/develop/guides/filesystem/). If the target file or the layout
you expect has changed, skip the mod and report the mismatch. A previous release's
copy can be incompatible even if the path still exists.

## Install and Remove

### Apply the Mod at Boot

None of the above survives a reboot. A mod is a
[startup script](/develop/guides/startup-script) plus the files it mounts.

### Undo a Mod

Use `umount` on the target. For example, if the directory example is still mounted
in this shell, the command is the following.

```bash
umount "$demo/original"
```

That fails while something still holds the file. Rather than forcing it, take the script
out and reboot. The mod is gone and nothing was pulled out from under a running process.

## Troubleshooting

### The TV Does Not Boot

If Homebrew Channel displays a failsafe alert, leave the TV on while you identify
the last change. [Failsafe mode](/develop/guides/startup-script/) skips startup
hooks for that boot. Disable the affected mod in its app or remove only its own
startup link before rebooting. Keep the network isolated during recovery.

If the TV never reaches that point, the script-based recovery path may be unavailable.
Stop repeated power cycles. Record the last change, any visible error and whether
the launcher appeared. Seek model-specific service advice before attempting a reset.
