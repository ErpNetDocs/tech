# Authentication

The sign-in options on the @@erpnet ID site depend on your instance settings and the application you open.

| Sign-in method | How to sign in |
| --- | --- |
| [Passkey](passkeys.md) | Select **PIN, face or fingerprint** and confirm on your device or security key. |
| Password | Enter your username or email and your @@erpnet password. |
| Microsoft Entra ID | Use your Microsoft work or school account. |
| Google | Use your Google account. |
| Global ERP.net | Select **Sign in with Global ERP.net** and use your global account. See [Instance and Global ERP.net passkeys](passkeys.md#global-passkeys). |

Administrators can [set up Microsoft Entra ID](azuread.md) or [set up Google sign-in](google.md) for their instance.

## Account creation

A passkey belongs to an existing account. For sign-in through an external provider, the provider's **Auto Create Account** setting determines whether @@erpnet can create a user on the first sign-in. New provider records default to **Not Allowed**.

| Setting | When there is no matching @@erpnet user |
| --- | --- |
| Not Allowed | Sign-in requires an existing user. |
| Create External User | Creates an external community user. |
| Create Internal User | Creates an internal user in the provider's domain. |

The requesting application's user-type restrictions still apply. Review the policy for each provider before enabling automatic account creation.

## Application integration

For guidance on registering an application and obtaining tokens from @@erpnet Identity, see the [Developer authentication docs](https://docs.erp.net/dev/auth/overview.html).
