# Accounts and access

Open **My account** from the user menu. Choose what you want to do.

- [Get an account or reset a password](#registration-and-recovery)
- [Change my name, email or language](#your-account)
- [Sign in with a passkey](#sign-in-with-a-passkey)
- [Use my phone](https://github.com/kinouzero/canabicultarr/wiki/installation#install-on-a-phone) or [save an offline copy](#save-sites-and-plants-for-offline-use)
- [Manage other users](#manage-users) as an administrator

## Your account

| Tab | Purpose |
| --- | --- |
| Profile | Display name, email and account identity |
| Preferences | Language, theme and personal display choices |
| Access | Effective permissions and location access |
| Security | Passkeys, local password, sessions, linked identity and mobile devices |
| Notifications | Email/browser preferences, language and subscriptions |

In **Profile**, choose the pencil to edit your display name or request an email change. Verify the new address before it replaces your current one. Your profile picture can come from Gravatar.

![Marie Jane’s profile showing her display name, email address, and access profile](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/profile.png)

In **Preferences**, choose your language and appearance. By default, the app uses your browser language and system appearance.

![Language and appearance in Marie Jane’s account preferences](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/account.png)

A linked OIDC provider is displayed with its configured name/icon. Identity association is explicit; an email match alone does not link accounts. Password options depend on whether local authentication is enabled and the account has local credentials.

## Sign in with a passkey

1. Sign in to your existing account on the address configured in `APP_URL`. For a local configuration that uses `127.0.0.1`, use `localhost` on the same port.
2. Within ten minutes, open **My account → Security → Passkeys** and choose **Add a passkey**. Give it a name and confirm in your browser using your device, password manager, or security key.
3. On your next visit, choose **Sign in with a passkey**. The browser lets you select the account and confirm with your device.

Use a DNS name with trusted HTTPS on a network, or `http://localhost` for local use. Browsers reject numeric IP addresses for passkeys. Passkeys are scoped to the configured hostname, so register a new key if you change it. The same settings page shows each key’s last use and can remove it from the account. The device may retain its copy in the credential manager until you remove it there. Keep another sign-in method or a second passkey available for account recovery.

Passkeys work independently of password sign-in and OIDC. Set `AUTH_PASSKEYS_ENABLED=false` in the server environment to disable them. The initial administrator and new accounts still follow the existing setup and activation flows.

## Pair a phone

You can sign in from a phone without pairing. Pairing registers the current browser session so you can save an encrypted copy and prepare changes offline.

1. [Connect the phone](https://github.com/kinouzero/canabicultarr/wiki/installation#install-on-a-phone) and open the same trusted HTTPS address on the computer. A local-only address such as `127.0.0.1` cannot issue a code.
2. On the computer, open **My account → Security → Mobile devices → Pair a phone**. On Mac you can also open **Pair a phone** from Desktop.
3. Scan the QR code with your phone within five minutes. Sign in with the same account, name the device, and confirm.
4. If the QR code opens a different browser from the one you usually use, open **Mobile devices → Use a pairing link** in your preferred browser or installed web app and paste the link there.

Each code works once. Creating another code replaces the pending one. Remove a registration from the mobile device list when you stop using it. The browser's paired status belongs to its current signed-in session. Use the session controls to sign out sessions. If the phone opens a new session, pair it again.

### Save sites and plants for offline use

The **Offline access and sync** section shows whether this browser is paired, when the saved copy expires, and how many actions are waiting to sync. If you see a setup message, follow it before trying to save a copy.

In **My account → Security → Offline access and sync**, set a separate passphrase and choose **Save offline copy**. The paired browser saves up to 50 accessible sites, 100 non-archived plant summaries within those sites, and 50 recent site journal notes in an encrypted copy for 24 hours. Plant summaries include the name, strain, stage, and location. Open **Plant records** to filter the saved list. Reopen the app at its home address without a connection, then enter the same passphrase to read the copy. Use **Lock copy** to hide the saved information again. Save the copy again while online to apply new, corrected, or removed journal entries.

Signing out, changing accounts, or discovering revoked access after reconnection clears the copy. A device that is offline cannot receive a remote revocation until it reconnects. To remove the local copy yourself, choose **Delete offline copy**. Reopen the app while online after an update so the browser can activate the new offline page. Plant edits, readings, and edits to existing journal entries require a connection.

### Queue a journal note

After unlocking the offline copy, choose a site, enter a title and note, then choose **Queue journal note**. Each note stays in the browser's encrypted queue. The queue holds up to 20 pending actions and survives closing the app and expiration of the site directory. Clearing site data or a browser storage eviction can remove the queue.

### Queue plant maintenance

After unlocking the copy, open **Plant records**. Select an eligible plant, enter the maintenance type and an optional comment, then choose **Queue maintenance**. The draft captures the plant version and the time you recorded the action.

### Queue watering or a planned plant

In **Plant records**, you can record a completed manual watering. Choose an eligible plant and enter the volume and comment if you know them. When an active recipe was saved and you have stock permissions, choose **Watering with fertilizer**. The app proposes the configured water volume and dose per liter. Adjust the dose, choose a stock source, or deselect individual products before saving. The offline queue holds one watering or maintenance draft per existing plant so each draft refers to a single version of the record.

Use **Queue planned plant** to choose a saved strain and location. The name is optional. The form shows up to 100 active strains and 100 accessible location choices. When sent, the plant starts in the awaiting-sowing stage. The server checks the strain, seed stock and location. Creating the awaiting-sowing plant leaves seed stock unchanged. Fertilizer stock is deducted when the server accepts a watering action. The server still checks the recipe, the flush period and the available stock. If the recipe changes or the stock is too low, review the retained draft with **Review pending actions**. Use the online app to operate pumps.

### Attach a photo or document

Add one supported file to a maintenance or watering draft. To add a photo directly to a plant gallery, select the plant in **Plant records**, pick a JPEG, PNG, or WebP image, and choose **Queue gallery photo**. The photo becomes part of the gallery after confirmation from the server. The existing cover photo stays selected. JPEG, PNG, WebP, PDF, TXT and CSV are supported. Each file can be up to 2 MiB, with a combined limit of 4 MiB in the encrypted queue. Pending actions show the filenames before you send them. If the browser runs out of storage, the app keeps the form open and leaves previously queued drafts intact.

Files upload to the private library before the app records the action. If the connection drops, send the pending actions again. The upload may restart from the beginning and reuses its ID to avoid creating another document. If the file upload succeeds but the action is rejected, the document remains in the library. Review the draft and the plant before recording the action again.

### Read saved library files

While online, open **My account → Security → Offline access and sync**, choose **Choose offline files**, and search the library. Select up to four files of 2 MiB each, then enter your offline passphrase and save the copy. Search returns the 30 most recent matching eligible files. A new selection replaces the saved files.

Unlock the offline page and open **Offline files**. Images and text files have a preview. PDF files can be downloaded from the copy and opened on the device. The encrypted selection expires after 24 hours. If the server reports that a saved file has changed or is no longer accessible, the browser removes the saved file selection during revalidation. Use **Remove offline files** to clear this selection while keeping the site copy. Files downloaded outside the app remain on the device.

### Check the sync status

Open the main menu. The summary above the installation help shows pending actions, how many of them have a conflict, and when this browser last saved an offline copy or completed a send. Select it to open **Security**, then choose **Offline access and sync**.

- **No connection** means the browser is offline. Reconnect before sending changes.
- **Waiting to sync** means actions are still on this device. Choose **Unlock to sync** when you are ready.
- **Sync failed** means a send did not finish. Check your connection and review any refusals before retrying.
- **Review conflicts** means the server and a draft disagree. Read the refusal and check the current record before recording the action again.

Counts are for the signed-in account on this browser. Conflicts are included in the pending count. Draft contents and refusal details remain encrypted until you unlock them.

### Send or review pending actions

When online, return to **My account → Security → Offline access and sync**, enter the same offline passphrase and choose **Send pending actions**. Use **Review pending actions** to read or discard individual drafts. The last specific refusal stays encrypted with its draft and is shown after unlocking on a later visit. Only receipts from the server remove sent drafts. Retrying an upload uses the same operation identifier. The server checks the paired session and current record access. If a plant changed after you saved the copy, its watering or maintenance draft remains queued. Review the plant online before recording the action again. If the server rejects a watering or maintenance timestamp, the review dialog shows the recorded time and keeps the draft. For an action dated in the future, retry once that time has passed on the server.

When you open the app online with pending actions, choose **Unlock to sync** and enter your offline passphrase. You can also choose **Auto-sync for 15 minutes** in account security. Synchronization starts after unlocking, and resumes after reconnecting or returning to the app while the session is active. You can navigate to other pages during the session. Reloading or closing the app, signing out, changing account, stopping sync, or reaching the 15-minute limit clears the passphrase from memory. A new app session requires unlocking again. The offline page shows its pending count after unlocking.

On the offline page, unlock your copy and expand **Review pending actions** to read the entries, attachment names and recorded refusals. If the site copy has expired, choose **Unlock pending actions**. This opens the read-only queue for up to five minutes, without restoring the expired site or library data. Leaving the page or locking it closes the review immediately.

Signing out or removing the current mobile registration clears the queue. Send your drafts first to record them on the server.

## Registration and recovery

The sign-in options you see depend on how your installation is set up.

![Sign-in screen with email, password, and language selection](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/login.png)

- **I was given a site address.** Open it. If you see **Sign up**, create an account and follow the link in your activation email. Otherwise, ask the administrator for access or use the sign-in provider they assigned.
- **My activation link expired.** Request a new email with **Send activation email**. Use the latest message. If the button in the message fails, copy its fallback link into the browser.
- **I forgot my password.** Use the password recovery link on the sign-in screen if it appears. If you normally sign in through an external provider, recover your password there.

**For administrators** — Set up outgoing mail before enabling public registration under **Settings → Connections → Authentication**. New local accounts start with the Observer profile. Password recovery requires an enabled recovery option, mail, and a trusted public recovery URL. Test another administrator sign-in method before disabling passwords. Changing a password or revoking a session can sign a user out of this app while leaving their external provider session open.

## Manage users

![User administration with account status](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/users.png)

Open an account's editor. Its tabs separate Account, Profiles and permissions, Locations and Password. Assign one or more profiles, then add individual grants or denials when needed. Configure culture-location and inventory-location access separately. Deactivating an account prevents application access. Changes to security-sensitive rights can revoke existing sessions.

## One authorization model

Profiles are the application's roles; there is no parallel role field. Profile permissions combine, individual grants add rights, and explicit individual denials take priority. Functional permission does not bypass location restrictions. The last active administrator cannot be removed or stripped of the administrative access needed to keep the instance manageable.

Select **Compare** in **Access profiles** and choose two or three profiles. Turn on **Show differences only** to see where their permissions differ. This comparison excludes exceptions granted or denied to individual accounts.

![Access profiles and their effective responsibilities](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/access-profiles.png)

| Default profile | Main responsibility |
| --- | --- |
| Administrator | Application administration and access management |
| Observer | Read accessible information |
| Grower | Plants and care in allowed locations |
| Cultivation manager | Culture records, locations and stock management |
| Technician | Hardware, channels and integrations |
| Stock manager | Inventory operations |
| Monitoring manager | Measurement channels and monitoring rules |

Inspect each profile's permission list for the exact saved rights. Administrators can duplicate and customize profiles. Changes affect all assigned accounts; use individual exceptions for a one-person difference. OIDC supplies identity, while application profiles supply authorization. Subsequent provider logins never automatically become administrators.
