# Install Desktop on your computer

Desktop keeps your records on this computer and opens the app in your browser. The installer includes everything needed to run it. You’ll need an email account that can send the activation message. You can leave phone access off until you’ve signed in.

**Already have a Canabicultarr address?** Open that address and sign in. Installing another copy creates a separate collection.

## 1. Pick a download

Open the [latest release](https://github.com/kinouzero/canabicultarr/releases/latest) and expand **Assets**. Look for the ending of the filename. Download just one installer.

- **Mac** — Check **Apple menu → About This Mac**. For an Apple M-series chip, download `macos-arm64.dmg`. For Intel, download `macos-x64.dmg`. Open the disk image, then **Install Canabicultarr**.
- **Windows** — Check **Settings → System → About → System type**. For an x64 processor, run `windows-x64.exe`. Open Canabicultarr from Start.
- **Debian-based Linux** — Choose `linux-amd64.deb` for a 64-bit Intel or AMD PC, or `linux-arm64.deb` for ARM64. Open the package with your software installer, then launch Canabicultarr.

Skip the source code downloads. Those are for developers.

The Mac package is not notarized and the Windows installer is unsigned. You may see a publisher warning. Only use the project’s release page. If you compare the file’s digital fingerprint (SHA-256) with **SHA256SUMS.txt** from that release and they differ, stop.

## 2. Set up outgoing email

The setup window opens in the app on Mac or in the browser on Windows and Linux. Keep **Local port** at **8420** unless another program already uses it. Leave **Local network HTTPS** off for now.

**SMTP** is the service that sends email. Desktop uses it to send your activation link. The password here belongs to the sending service. You’ll create a separate Canabicultarr password in step 3.

### If you use Gmail

1. Enable [Google 2-Step Verification](https://support.google.com/accounts/answer/185839).
2. Open [App passwords](https://myaccount.google.com/apppasswords), create one for Canabicultarr, and copy it. If this option is missing, check [Google’s account restrictions](https://support.google.com/accounts/answer/185833) or use another mail provider.
3. Choose **Use Gmail** in the installer. It fills in the server and port.
4. Enter your full Gmail address in both **Sender email** and **SMTP username**. Paste the app password into **SMTP password**. Keep your regular Google password private.

### If you use another mail provider

Find your provider’s outgoing mail settings. Enter the **SMTP server** and **SMTP port** they specify, the email address allowed to send mail, and the username and password they provide. **Sender name** is what recipients see in their inbox.

Choose **Install and open** on a new Mac installation or **Save and start** in the setup window. Wait for **Create the first administrator**.

## 3. Activate your account

1. Enter your name and an email address you can open on this computer.
2. Choose a new account password of at least 12 characters. Enter it again to confirm.
3. Select **Create administrator**. Keep Canabicultarr running.
4. Open the activation email **on this computer** and follow the link. At this stage the link points back to the computer running the app.
5. Choose **Open Canabicultarr** and sign in with your account email and the password from step 2.

**You’re ready when the dashboard opens.** An empty site list is normal on a new installation. [Create your first plant](https://github.com/kinouzero/canabicultarr/wiki/getting-started).

## Connect a phone

Do this only if you want to open the same collection from another device. Finish account activation first. Connect both devices to the same local network and keep the computer awake.

1. In Desktop, open **Change settings**. This stops the local server while you edit. Go to **Network** on Mac or **Local network HTTPS** on Windows and Linux.
2. Turn on **Allow access from this local network**. Use the suggested network name if available. If your phone cannot find it, use the computer’s private IPv4 address for both the address and certificate hostname.
3. Choose **Generate a local certificate**, then **Trust the certificate**. Transfer only the public certificate or iPhone profile from your installation. Keep the private key on the computer.
4. Follow the instructions below for your device. Check the certificate name and compare its fingerprint with the one shown in Desktop when available. Only approve a certificate from a computer you trust.
5. Save and start Desktop. On the phone, open the exact **https://** address shown by Desktop, including the port (normally **8443**). Sign in with the same account.

| Device | How to approve your local certificate |
| --- | --- |
| iPhone or iPad | Install the shared profile in **Settings → Profile Downloaded**. Then go to **Settings → General → About → Certificate Trust Settings** and turn on full trust for this certificate. [Apple’s illustrated instructions](https://support.apple.com/en-us/102390) |
| Android | In security settings, find **Install a CA certificate** and select the public certificate. The wording varies by device. |
| Mac running Desktop | Choose **Approve on this Mac**, confirm, then use **Check TLS trust**. |

When the site opens without a warning, [add it to your Home Screen](https://github.com/kinouzero/canabicultarr/wiki/installation#install-on-a-phone). [Pairing](https://github.com/kinouzero/canabicultarr/wiki/accounts#pair-a-phone) is optional for everyday browsing. It lets you save a copy for offline use.

For certificate replacement, removal, or a domain you own, see [Desktop network settings](https://github.com/kinouzero/canabicultarr/wiki/local-development#access-desktop-over-the-local-network).

## Keep a backup

1. Choose **Change settings** in Desktop and open the encrypted backup section.
2. Set a backup password of at least 12 characters and save the ZIP file. Keep a copy away from this computer and store the password separately.
3. To repeat this automatically, open **Automatic backups**, choose daily or weekly, select a folder and how many copies to keep, then save and start.

To recover, choose **Restore backup** during setup on a fresh Desktop installation before configuring it. Select the ZIP, enter the backup password, then start and sign in with your original account. See [backup limits and scheduling](https://github.com/kinouzero/canabicultarr/wiki/local-development#back-up-and-restore-a-desktop-profile).

**Updating?** Back up first, stop the server, quit the app, and run the new installer for the same computer. On Mac choose **Update and open**. The update reuses your existing records.

## Troubleshooting

| Problem | Try this first |
| --- | --- |
| No activation email | Check spam and the account email you entered. Review the sender and SMTP credentials. Gmail needs an app password. |
| The activation link fails on my phone | Open the email on the computer running Desktop while the server is running. |
| The local server won’t start | Check that the local port is free. If you just enabled network access, turn it off and try again. Use **Save startup log** or **Download startup log** for more detail. |
| My phone cannot reach the site | Check that Desktop is running, both devices can reach each other on the network, and you used the displayed HTTPS address. On the phone, `localhost` points to the phone itself. |
| I still see a certificate warning | Check the exact name or IP address and the iPhone trust switch. If you replaced the certificate, approve the new one on each device before signing in. |
| Times are wrong | Check the computer’s time zone, then restart the Desktop server. |
