# How to Submit

Host the release, describe it, open a pull request.

Read the [rules](/develop/guides/publishing/rules) first.

## Host the Release Yourself

The repository stores a pointer, not your IPK. Publish the IPK and its manifest together
in one release, reachable over HTTPS. A GitHub release works well.

`webosbrew-gen-manifest` from
[dev-toolbox-cli](https://github.com/webosbrew/dev-toolbox-cli) writes the manifest from a
built IPK. It records:

| Field | From |
| --- | --- |
| `id`, `version`, `type`, `title` | Your `appinfo.json` |
| `iconUri`, `sourceUrl` | You supply them |
| `rootRequired` | `true`, `false` or `optional` |
| `ipkUrl`, `ipkSize`, `ipkHash.sha256` | The IPK itself |

The hash and size describe one exact IPK, so generate a fresh manifest for every release.

For an app that runs in Developer Mode, the
[generator](https://github.com/webosbrew/dev-toolbox-cli/blob/main/packages/gen-manifest/src/main.rs)
takes these arguments. Substitute the actual package name, icon and project URL.

```bash
webosbrew-gen-manifest \
  --pkgfile com.example.demo_1.0.0_all.ipk \
  --icon https://example.org/icon.png \
  --link https://example.org/source \
  --root false \
  --output manifest.json
```

Open the JSON and check `ipkUrl`. The generator writes the file name. The
[repository resolves it](https://github.com/webosbrew/apps-repo/blob/main/repogen/pkg_manifest.py)
relative to the manifest URL. Upload both files together and keep the IPK name
unchanged. If the manifest downloads but installation returns 404, compare the
release asset name with `ipkUrl`, including case.

## Package File

Fork [apps-repo](https://github.com/webosbrew/apps-repo) and add one file,
`your-package-name.yml`, under `packages/`.

```yaml packages/org.webosbrew.hbchannel.yml
# Display name of your application
title: Homebrew Channel
# Publicly accessible HTTP/HTTPS URL, or data uri to icon image.
iconUri: https://raw.githubusercontent.com/webosbrew/webos-homebrew-channel/main/assets/icon160.png
# Publicly accessible manifest file of your application
manifestUrl: https://github.com/webosbrew/webos-homebrew-channel/releases/latest/download/org.webosbrew.hbchannel.manifest.json
# Category for your application
category: system
# See the repository's pool guidance below
pool: main
# Long description for your application, in Markdown format
description: |
  Description in markdown format, we suggest you to add some screenshots to help users understand
# Sponsor information, like .github/FUNDING.yml
funding:
  github: [ your-name ]
```

Point `manifestUrl` at a URL that survives a new release, such as a
`releases/latest/download/` path. Then a new release reaches users without another pull
request.

### Fields

The [package schema](https://github.com/webosbrew/apps-repo/blob/main/content/schemas/packages/PackageInfo.json)
rejects unknown top-level fields. Put the IPK hash in the generated manifest.
Keep catalogue metadata here.

| Field | Required | Notes |
| --- | --- | --- |
| `title` | Yes | 30 characters at most |
| `iconUri` | Yes | HTTP, HTTPS or a `data:` URI |
| `manifestUrl` | Yes | Should always resolve to your newest version |
| `category` | Yes | One of the categories below |
| `pool` | Yes | See the [repository guidance](https://github.com/webosbrew/apps-repo#add-your-application) on public source and closed apps |
| `description` | Yes | Markdown or HTML |
| `manifestUrlBeta` | No | Same as `manifestUrl`, for a beta channel |
| `shortDescription` | No | One line tagline, 80 characters at most. Overrides `appDescription` from the manifest |
| `detailIconUri` | No | Higher resolution icon for the detail page |
| `requirements.webosRelease` | No | Minimum release, from `/etc/starfish-release` |
| `requirements.deviceSoC` | No | SoC list, from `/etc/prefs/properties/machineName` |
| `group` | No | Slug from [groups.yml](https://github.com/webosbrew/apps-repo/blob/main/conf/groups.yml). Members share a category |
| `screenshots` | No | Ordered list of image URLs or objects with `url` and optional `caption` |
| `antiFeatures` | No | Map each [key](https://github.com/webosbrew/apps-repo/blob/main/conf/anti-features.yml) to a reason of 1–200 characters |
| `funding.github` | No | GitHub usernames, as in `.github/FUNDING.yml` |

For example, a client that depends on a closed service could include these fields.
The caption becomes alt text and a tooltip. Put instructions in the description.

```yaml
screenshots:
  - url: https://example.org/player.png
    caption: Player controls with the subtitle menu open
antiFeatures:
  NonFreeNet: Playback depends on the provider's closed streaming service.
```

### Categories

| Category | For |
| --- | --- |
| `homemedia` | Client for a server the viewer runs, such as Jellyfin |
| `streaming` | Client for an online streaming service |
| `multimedia` | Other audio and video tools |
| `game` | A game |
| `system` | System tools, such as a log viewer or network monitor |
| `utility` | Small utilities, accessories |
| `screensaver` | A screen saver |
| `launcher` | An alternative home screen |
| `amblight` | Ambient light, such as Hyperion |
| `internet` | Social networks and other internet services |

## Check Before You Submit

* `webosbrew-ipk-verify` reports which firmware releases the app should run on.
  It reads the package without running it, so it is a strong hint, not proof. See
  [Check Compatibility](/develop/guides/workflow)
* Install the IPK on a real TV from a clean state and launch it
* Test the oldest webOS release you claim to support. See
  [Can I Use](/develop/caniuse)
* Set `requirements.webosRelease` if your app needs a minimum release. The repository
  checks compatibility against the releases you name, rather than against all of them

## Submit

Open a pull request against [apps-repo](https://github.com/webosbrew/apps-repo).
Use the [submission template](https://github.com/webosbrew/apps-repo/blob/main/.github/pull_request_template.md)
to describe the app, confirm testing and disclose coding agent use. Check the
catalogue after the pull request merges and the repository rebuilds.
