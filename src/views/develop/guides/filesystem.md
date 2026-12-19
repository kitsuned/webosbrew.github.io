# Filesystem

Where an app lives on the TV, and what it is allowed to write.

## Read Only by Default

Most of the webOS filesystem is read only, and those partitions are signed squashfs images.

> [!WARNING]
> Do not go looking for a way to write to them. You will brick the TV, and a bricked TV is
> not something homebrew can undo. Read the [warnings](https://rootmy.tv/warning) first.

[System Mods](/develop/guides/system-mods) covers the way this is done instead, which is to
apply a change at run time and leave the original untouched.

## Where Your App Lives

For a standard internal installation through Developer Mode or Homebrew Channel,
look in `/media/developer/apps/usr/palm/applications/<appid>`. Services sit
beside applications under `/media/developer/apps/usr/palm/services/<serviceid>`.

Keep assets relative to the installed app when possible. Homebrew Channel can
itself be installed elsewhere. Its [getConfiguration response](https://github.com/webosbrew/webos-homebrew-channel/blob/v0.8.0/services/service.ts#L549-L564)
includes `homebrewBaseDir`, derived from its service directory. That describes
Homebrew Channel's location, not the location of every other app.

`/media/cryptofs/apps/` is where Content Store apps go, the Developer Mode app among them.
An app sitting there needs valid DRM info before it will run, so nothing you build goes
here.

## Writing Data

> [!WARNING]
> The jailer sets the app directory permissions wrong before webOS 4. On webOS 3 a freshly
> installed app gets an unwritable app directory, and a reboot fixes it. On webOS 1 and 2
> nothing fixes it.
>
> A native app on those releases cannot count on saving next to itself. Pick a writable path
> from the start.

The webOS 3 case is the one that slips through. Your development TV has been rebooted since
you installed, so it works for you, and it fails for whoever installs the app and opens it
straight away.

`/tmp` is writable everywhere and cleared on boot. That suits a cache, and rules it out for
anything you want back.

On a rooted TV, a [startup script](/develop/guides/startup-script/) can use
`/var/lib/webosbrew/` for persistent state. Check access from the process that
actually writes the file. A successful write from a root shell tells you nothing
about access from a jailed app.

### Small settings in db8

For a JavaScript service that has access to db8, keep small records in
`com.palm.db`. The service makes Luna calls with its own identity.
`com.palm.tempdb` is the temporary database. The
[LunaRPC client](https://github.com/kitsuned/LunaRPC/blob/master/packages/bridges/service/src/db8/db8.ts)
shows the request bodies for both.

Suppose the service ID is `com.example.demo.service`. Register a kind with
`luna://com.palm.db/putKind` and wait for success before writing.

```json
{
  "id": "com.example.demo.service.settings:1",
  "owner": "com.example.demo.service"
}
```

For a kind dedicated to one settings record, call `luna://com.palm.db/mergePut`
to create or update it.

```json
{
  "query": { "from": "com.example.demo.service.settings:1" },
  "props": { "_kind": "com.example.demo.service.settings:1", "enabled": true }
}
```

Read it with `luna://com.palm.db/find` and the same `query` object. An empty
`results` array is a reason to use defaults. A failed call is a reason to check
the caller, owner and service permissions before writing again.

> [!IMPORTANT]
> The example query matches **every record in the kind**. Use a narrower query
> for multiple profiles. Keep writes in one service and wait for each operation
> to complete before starting the next.

## Removable Media

A USB drive mounts under `/tmp/usb`, not `/media`. Anyone expecting the desktop Linux
layout looks in the wrong place first.

The path nests the partition inside the disk. A first partition on a first disk lands here:

```text
/tmp/usb/sda/sda1
```

Do not hard code that. Walk `/tmp/usb/*/*` and take what is there, because the letters move
with what is plugged in and in what order.
