# Accounts and access

Use the account area in the menu for your own identity, preferences and security. Administrators use **Administration → Users** to manage other accounts and access profiles.

## Your account

| Tab | Purpose |
| --- | --- |
| Profile | Display name, email and account identity |
| Preferences | Language, theme and personal display choices |
| Access | Effective permissions and location access |
| Security | Local password, sessions and linked identity |
| Notifications | Email/browser preferences, language and subscriptions |

![Account preferences with the shared account tab bar](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/account.png)

You can edit your display name and request an email change. The new address requires verification before it replaces the verified address. Gravatar can provide the avatar. Browser language and system appearance supply defaults until you choose preferences.

A linked OIDC provider is displayed with its configured name/icon. Identity association is explicit; an email match alone does not link accounts. Password options depend on whether local authentication is enabled and the account has local credentials.

## Registration and recovery

Public registration appears only when enabled in **Settings → Connections → Authentication**. New local accounts require email activation before sign-in and start with the Observer profile. Configure SMTP first. Disabling password sign-in removes local login as an available method; verify an alternative administrator login before doing so.

Account activation, email changes and password recovery use branded emails with a clear action button, an expiry reminder and a copyable fallback link. Each message also includes a plain-text alternative. The embedded logo does not require loading a remote image.

Forgotten-password recovery is opt-in and requires configured email plus a trusted public recovery URL. Use the sign-in page link when available. Changing your password or revoking sessions can sign you out; it does not sign you out of the external identity provider.

## Manage users

![User administration with account status](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/users.png)

Open an account's editor. Its tabs separate Account, Profiles and permissions, Locations and Password. Assign one or more profiles, then add individual grants or denials when needed. Configure culture-location and inventory-location access separately. Deactivating an account prevents application access. Changes to security-sensitive rights can revoke existing sessions.

## One authorization model

Profiles are the application's roles; there is no parallel role field. Profile permissions combine, individual grants add rights, and explicit individual denials take priority. Functional permission does not bypass location restrictions. The last active administrator cannot be removed or stripped of the administrative access needed to keep the instance manageable.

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
