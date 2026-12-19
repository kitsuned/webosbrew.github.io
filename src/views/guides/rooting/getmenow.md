# GetMeNow (GetMeIn)

GetMeIn is the name used in the original 2019 discussion. GetMeNow is a related
name readers may encounter in older instructions for early webOS TVs.

## Why old reports disagree

[The project history](/rooting/exploits/#getmein) records a change to the Developer
Mode jail configuration in April 2024. The jail defines which parts of the system
a developer app can see. LG can update that configuration independently of a full
firmware release. Keeping the same TV software version therefore does not preserve
the environment described by a 2019 post.

## What to check on an older TV

First identify the installed webOS release. A software number beginning with
`03.` alone does not establish that the TV runs webOS 3. Then check the minimum
release in the [app catalogue](https://repo.webosbrew.org/). An app that needs a
newer [web engine](/develop/guides/web-app/web-engine/) can still fail after a
successful install.

For ordinary app installation, check whether LG offers
[Developer Mode](/devmode/) on the TV.
