# faultmanager

The name can refer to a webOS fault handling service or to a community project
named after it. Seeing the service in a crash report does not establish the
security status of the installed software.

## What does an unknown firmware mean?

A common source of confusion is a TV with a software version newer than the
last entry for its firmware family. A blank patch field in a database can mean
that nobody has reported a result for that build. Treat that combination as
**unknown**. A statement such as “no patched firmware” in a dated post describes
what the author knew at publication.

When comparing reports, keep these fields together.

* The full retail model and the firmware family, if known.
* The installed **software version**, including all components.
* The **webOS release**, recorded separately. See [Vocabulary](/develop/guides/vocabulary/).
* The date of the report and the version of Homebrew Channel if it was already installed.

## After a restart

Check separately whether the app was installed and whether Homebrew Channel
reports root access. A reboot or a crash by itself confirms neither. If Homebrew
Channel displays a failsafe alert, read about [startup timing](/develop/guides/startup-script/)
before rebooting again.

* Previous
    * [Rooting overview](/guides/rooting/)
