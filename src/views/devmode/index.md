# Dev Mode

Use officially supported development mode to install homebrew apps and games.

> ### Before You Begin
>
> Please read every step carefully before proceeding.
>
> #### :bi-info-circle: What's Needed
> 1. A computer or smartphone

## Get Started

### Get a Developer Account

1. Visit [webOS TV Developer](https://webostv.developer.lge.com/), select "Sign In"

   ![webOS TV Developer Home](webos.tv.developer_home.png)
2. You will be redirected to LG Account login page. If you don't have an account, select "CREATE ACCOUNT"

   ![LG Account Login](lgaccount.sign_in.png)
3. You'll see a pop-up window. Select country and click "CONFIRM"

   ![LG Account Select Country](lgaccount.select_country.png)
4. Accept terms & conditions and click "AGREE"

   ![LG Account Terms & Conditions](lgaccount.terms.png)
5. Input your email address and password, check required checkboxes, and click "CONFIRM"

   ![LG Account Create Account](lgaccount.create_account.png)
6. You'll receive an email to verify your email address. Click the link in the email to verify your email
   address.

   ![LG Account Verify Email](lgaccount.verified.png)
7. Go back to the LG Account login page and login with your email and password

   ![LG Account Login](lgaccount.sign_in_2.png)

Now you'll be able to use this account to log in to Developer Mode app on your TV.

### Install Developer Mode App

1. Open LG Content Store, search for "Developer Mode"

   ![LG Content Store](contentstore.search_box.png)
2. Select "Developer Mode" app

   ![Developer Mode App](contentstore.search_result.png)
3. Click "Install" to download and install the app

   ![Developer Mode App Install](contentstore.devmode.png)

### Enable Developer Mode

1. Launch Developer Mode app
2. Login to Developer Mode app with developer account

   ![Developer Mode Login](Login_of_Dev_Mode_App_l87hq9.webp)
3. Enable Developer Mode and wait for TV to restart

   ![Developer Mode Enable](Dev_Mode_Status_On_qqzjd4.webp)

### Prepare for Device Setup

1. Launch Developer Mode app again
2. Ensure "Dev Mode Status" is ON
3. Enable Key Server <i class="bi bi-question-circle-fill" data-bs-toggle="tooltip"
   data-bs-title="Key Server is used when you add TV to your computer"></i>

4. Add the TV in [webOS Dev Manager](https://github.com/webosbrew/dev-manager-desktop)
   or LG's CLI. Use the IP address and the case-sensitive **Passphrase** on the TV.
   The passphrase has six characters. Keep it out of screenshots.

For a graphical setup, follow [webOS Dev Manager](/devman/). To install Homebrew
Channel and browse the catalogue, continue with the
[quick guide](/guides/devmode/quick-guide/).

## Check the connection

With [LG's CLI](/develop/guides/env-setup/), register the TV as `myTV` using
`prisoner` on port `9922`. Skip the first command if you have already registered it.

```bash
ares-setup-device
ares-novacom --device myTV --getkey
ares-device --system-info --device myTV
```

The second command asks for the passphrase. The last one prints information about the TV.
Once that works you can close Developer Mode.

## Keep the session active

Open Developer Mode while the TV is online. Check the remaining time, choose **EXTEND**
before it reaches zero and check the new value. The counter on screen is the one to use,
even if you have set up automatic renewal.

[LG documents two cases](https://webostv.developer.lge.com/develop/getting-started/developer-mode-app)
that are easy to miss. The TV can disable Developer Mode on a reboot after time runs out,
or after ten reboots without a network connection. Disabling it removes apps installed
through Developer Mode. An expired session cannot be extended. Enable Developer Mode
again and reinstall the missing apps.

## Troubleshooting

### Key Server is off after a restart

This is normal. Key Server supplies the key when pairing a computer. **Dev Mode Status**
is the switch to check if a previously paired computer can no longer connect.

### Key Server is on but pairing fails

Compare the saved IP address with the one on the TV. Use the **Developer Mode** connection
in Dev Manager. A successful ping only shows that the address answers ping. It says
nothing about the key or the SSH service.

If the TV has pending user agreements, review them under **Settings → General → User
Agreements**. [One report](https://github.com/webosbrew/dev-manager-desktop/issues/163#issuecomment-1850806539)
links a Key Server failure to the agreement screen. Try pairing again after resolving
any prompts.
