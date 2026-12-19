# Rooting

Decide which features you need before changing the TV. Installing Homebrew Channel
and giving it root privileges are separate decisions. For app installation alone,
try the [Developer Mode quick guide](/guides/devmode/quick-guide/).

> [!WARNING]
> Changes made with root privileges can prevent the TV from booting. Review the
> [risks and recovery limits](/guides/rooting/) before changing the system.

{{> rooted-vs-devmode }}

## Can I root my TV?

[CanI.RootMy.TV](https://cani.rootmy.tv) records information by model and firmware.
Check that you have the **software version** and the **webOS release** in the right
fields. A software number such as `03.30.60` is a firmware build. A webOS number
such as `8.3.0` is a platform release. See [Vocabulary](/develop/guides/vocabulary/).

If your build is newer than the last report, treat its status as unknown. Firmware,
system apps and Developer Mode configuration can change independently. A date on
a tutorial cannot replace information for the exact build.

## Rooting methods

### faultmanager

[What an unknown result means](/guides/rooting/faultmanager/), including the
difference between a crash report and a confirmed installation.

### DejaVuln

See the [guide](/guides/rooting/dejavuln/) and the
[distinction between ASM and CBox](/guides/rooting/asm/).

### WTA

[WTA](/guides/rooting/wta/) appears in both TV and signage discussions.
Check the product line before interpreting an advisory.

### crashd

[The crashd history](/guides/rooting/crashd/) explains how permissions can
change while the firmware number stays the same.

### RootMy.TV

[RootMy.TV v1 and v2](/guides/rooting/rootmytv/) were separate releases.
A restart alone does not confirm that Homebrew Channel was installed.

### GetMeNow

[GetMeNow and GetMeIn](/guides/rooting/getmenow/) appear in older instructions
for early webOS releases.

### NVM

> [!CAUTION]
> [NVM debug mode](/guides/rooting/nvm/) concerns board-level settings.
> Opening a TV exposes dangerous voltages and can cause fatal electric shock.
> Leave internal work to qualified service personnel.
