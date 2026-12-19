# Publishing

Getting an app into the [homebrew app repository](https://repo.webosbrew.org/).

You made an app, and you want other people to have it. Handing out the IPK yourself already
works, from a GitHub release or anywhere else. Getting it listed in Homebrew Channel is the
extra step, and that is what these pages cover.

The repository stores a pointer, not your IPK. You host the release, one small YAML file in
[apps-repo](https://github.com/webosbrew/apps-repo) points at it, and merging that file is
what puts your app in front of users.

## What changes on the next release?

| File | Who reads it | When to change it |
| --- | --- | --- |
| `appinfo.json` | Packager and TV launcher | Set the new version before building |
| `.ipk` | Installer | Build it from the release source |
| Release manifest | Repository generator | Generate it from the final IPK |
| `packages/<id>.yml` | Catalogue | Change the description, requirements, category or manifest address as needed |

For example, a release can contain `demo_1.2.0_all.ipk` and `manifest.json`.
The next one contains `demo_1.3.0_all.ipk` and a new `manifest.json`. Keep the
manifest name stable and put the versioned IPK name inside it. A catalogue entry
pointing to the latest release's manifest can then stay unchanged.

If you only need to share a preview, send testers to the IPK on your release page.
For a separate catalogue, see [Self-Host a Repository](https://github.com/webosbrew/apps-repo#self-host-a-repository).
A single app manifest and a catalogue are different files.

## Submit to the central catalogue

* **[Rules](/develop/guides/publishing/rules)** — read these first. A submission that
  breaks one gets rejected whatever else is right.
* **[Guidelines](/develop/guides/publishing/guidelines)** — check how the rules apply
  to a port, a media client or a system mod.
* **[How to Submit](/develop/guides/publishing/how-to)** — host the release, write the
  package file, check it, open the pull request.

Not there yet? The [Getting Started](/develop/guides) guides cover setting up and building,
and [Development Workflow](/develop/guides/workflow) shows where publishing sits in the
whole process.

* Next
    * [Rules](/develop/guides/publishing/rules)
