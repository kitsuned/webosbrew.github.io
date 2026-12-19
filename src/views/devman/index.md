# webOS Dev Manager

Use [webOS Dev Manager](https://github.com/webosbrew/dev-manager-desktop/releases/latest)
to install an app from your computer, browse the TV's files or open a terminal. Pick the
download for your operating system under **Assets**.

## Which connection do I choose?

| What you set up on the TV | Choice in Dev Manager | Connection |
| --- | --- | --- |
| LG's Developer Mode app | Use Developer Mode | `prisoner` on port `9922` |
| The Homebrew Channel SSH server on a rooted TV | Use SSH Server by Homebrew Channel | `root` on port `22` |
| Your own SSH server or port | Setup manually | Your server's settings |

You can install Homebrew Channel through Developer Mode. Seeing its icon on the Home
screen tells you nothing about which server is running. If you followed the
[Developer Mode guide](/devmode/), stay with the first choice.

## Add a TV in Developer Mode

1. On the TV, open Developer Mode after the restart. Check **Dev Mode Status** and turn
   on **Key Server**.
2. On the computer, add a device and choose **Use Developer Mode**. Give the TV a name
   you will recognise and enter its current IP address. Leave out `http://` and the port.
3. Enter the six characters shown under **Passphrase** exactly, including case.
4. Finish setup and open **Apps**. A list of installed apps confirms the connection.

## Install an app

Open **Apps** and choose **Available** to browse the catalogue. If the author sent you
to a release page instead, download the file ending in `.ipk` to your computer and use
the install action in **Apps**. GitHub's source archives contain the project files. They
cannot be installed as a package.

If you can list installed apps but a download fails, try the author's release page.
Installing a local IPK separates a download problem from a connection to the TV.
Only install packages from a source you trust.

### Certificate errors in Homebrew Channel

If you see `unable to get local issuer certificate`, check whether it happens
on one download or every app. Note the Homebrew Channel version before changing
system settings. The [changelog](https://github.com/webosbrew/webos-homebrew-channel/blob/main/CHANGELOG.md)
records a switch to bundled CA certificates in 0.7.0. Older installation advice
may assume a different trust store. Check for an update in Homebrew Channel or
use the [official releases](https://github.com/webosbrew/webos-homebrew-channel/releases).

If the TV is rooted, read the project's update instructions first. Replacing
Homebrew Channel itself can affect the privileged service. Keep any certificate
checks enabled.

## When setup fails

* **The TV cannot be reached.** Check its current address, especially after a router
  restart. Guest Wi-Fi can isolate clients even when both have internet access.
* **Fetching the key fails.** Reopen Developer Mode and enable Key Server while adding
  the TV. You can leave it off once the computer has the key.
* **SSH authentication fails.** Check the profile above before changing credentials.
  The Developer Mode passphrase belongs to the key from LG's app. The Homebrew Channel
  server has its own authentication settings.

See the [connection wizard](https://github.com/webosbrew/dev-manager-desktop/tree/main/src/app/add-device/wizard)
and [privacy policy](/devman/privacy-policy/).
