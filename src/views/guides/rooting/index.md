# Rooting

Start with the app you want to use. Check its entry in the
[homebrew catalogue](https://repo.webosbrew.org/) for the webOS requirement and
whether it needs root.

## Why Root?

### Install Apps without Developer Mode

[Developer Mode](/devmode/) is enough for many apps. It requires an account and
a session that has to be renewed. A rooted installation can run independently
of that session. Compare the options in [Rooted vs Dev Mode](/rooting/).

### Gain More Control

A system screensaver replacement or a boot-time service can need privileges
that the standard app sandbox lacks. An app with optional root features may still
work in Developer Mode. Check which specific feature you need.

### Free Up Space

Start with the installed apps list and remove unused apps through the TV's UI.
A large file in a read-only system image and free space for user apps are different
things. Hiding a system file with a mount cannot reclaim space in that image.

## Risks of Rooting

### Warranty

Check the service terms for your region before modifying the TV. Keep a record of
which changes you made and how to undo each one.

### Bricking Risk

A failing startup script can prevent normal startup. The
[Homebrew Channel failsafe](/develop/guides/startup-script/) can help if the TV
gets far enough into boot to run it. It cannot repair damaged system partitions.

### Security Issues

Keep remote access off unless you need it. Homebrew Channel's
[Telnet server](https://github.com/webosbrew/webos-homebrew-channel#features)
provides an unauthenticated shell. Other devices on the local network can be a
risk even when the TV is behind a router.

### Firmware Updates & Factory Reset

An update can change startup behaviour. A factory reset can remove apps and
settings. Keep copies of your configuration and assume you might lose privileges.
A method that worked on a previous release may no longer be available.

## Rooting Methods

These names appear in older guides and support discussions. The pages explain
which component a report refers to and what changed over time.

| Topic | Background |
| --- | --- |
| [GetMeNow and GetMeIn](/guides/rooting/getmenow/) | Early Developer Mode configurations |
| [RootMy.TV](/guides/rooting/rootmytv/) | Two generations of a browser-based project |
| [crashd](/guides/rooting/crashd/) | Crash reporting and changes to the jail |
| [ASM](/guides/rooting/asm/) and [DejaVuln](/guides/rooting/dejavuln/) | Separate services handling metadata |
| [WTA](/guides/rooting/wta/) | Consumer TV and signage reports |
| [faultmanager](/guides/rooting/faultmanager/) | How to read an unknown firmware result |
| [NVM](/guides/rooting/nvm/) | Hardware terminology and safety |
