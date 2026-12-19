# Install Third-Party Apps with Developer Mode

Use a computer to install Homebrew Channel once. After that you can browse, install and
update apps from the TV using the remote.

## Pair TV to Computer & Install Homebrew

1. [Enable Developer Mode](/devmode/). After the TV restarts, reopen the app, check
   **Dev Mode Status** and turn on **Key Server**. Leave this screen open.
2. Download [webOS Dev Manager](https://github.com/webosbrew/dev-manager-desktop/releases/latest)
   for your computer from **Assets**.
3. Add a TV and select **Use Developer Mode**. Enter the IP address and the six-character
   **Passphrase** shown by the TV. Capitalisation matters.
4. Choose **Finish**, then open **Apps → Available** and install **Homebrew Channel**.
5. Check that Homebrew Channel appears in the installed app list. Close Developer Mode.
   You can leave Key Server off between pairings.

## Using Homebrew Channel

Press **Home** on the remote. Open **Homebrew Channel**, select an app and read its
requirements before installing. Skip apps that require root. Installing Homebrew Channel
through Developer Mode gives you the catalogue and keeps the Developer Mode time limit.

If an app is missing from the catalogue, check the author's releases for a file ending
in `.ipk`. You can install that file from your computer with Dev Manager. Keep the
release link handy for updates.

### Update or reinstall an app

Open the app's details in Homebrew Channel and choose **Update** if available.
To reinstall the same version, press **5** on the details screen. The
[button changes to Reinstall](https://github.com/webosbrew/webos-homebrew-channel/blob/v0.8.0/frontend/views/DetailsPanel.js#L415-L421).
Check any backup or migration advice from the app author before reinstalling.

## Keep your apps installed

While the TV is online, open Developer Mode and select **EXTEND** before the counter
reaches zero. Check that the time increased. If the session expires, the TV can remove
your apps at the next reboot. See
[LG's session rules](https://webostv.developer.lge.com/develop/getting-started/developer-mode-app).

### Auto-Renew Developer Mode

In Dev Manager, open **Info → Renew automatically…**. The
[Shell Script tab](https://github.com/webosbrew/dev-manager-desktop/blob/main/src/app/info/renew-script/renew-script.component.html)
lets you save a script for a computer on your network. Schedule it on a machine that
will be running when renewal is due. Opening the dialog alone schedules nothing.
Run it once as a regular user with the TV on and check the remaining time. The
[script template](https://github.com/webosbrew/dev-manager-desktop/blob/main/src/app/info/renew-script/renew-script.sh.ts)
uses curl, jq and OpenSSH. After a successful read it can reuse a cached token
while the TV is off. Keep the script, cache and renewal URL private. The URL
contains your session token.

If you already use Auto Dev Token Refresh, check the TV's counter even if the app says
you are registered. [Registration](https://github.com/LucifersCircle/WebOS-Token-Refresh-App/blob/main/src/app/app.js)
only tells you the external service has your token. Users have
[reported missed renewals](https://github.com/LucifersCircle/WebOS-Token-Refresh-App/issues/12).
Use **EXTEND** while there is still time.

## Other Recommended Apps

- [Stremio](https://www.stremio.com) - Free streaming app

Install via LG Content Store. [How to Use Stremio](https://bye.undi.rest)

- [Jellyfin](https://jellyfin.org) - Free and open-source media server

Install via LG Content Store or Homebrew Channel (for faster updates). [Jellyfin Clients / Tools](https://fmhy.net/video-tools#jellyfin-tools)

---
Proudly backed by [FMHY](https://fmhy.net/) and [webOS Homebrew](https://www.webosbrew.org/).

Guide Written by [wispy](https://gist.github.com/VVispy/)
