# Authentication

Administrators can configure external providers so users can sign in to applications through the @@erpnet ID site.

- Use Microsoft work or school accounts. [Set up Microsoft Entra ID](azuread.md).
- Use Google accounts. [Set up Google sign-in](google.md).

## Account creation

@@erpnet can sign in an existing active user or create a user on the first sign-in, depending on the provider's **Auto Create Account** setting. New provider records default to **Not Allowed**.

| Setting | When there is no matching @@erpnet user |
| --- | --- |
| Not Allowed | Sign-in requires an existing user. |
| Create External User | Creates an external community user. |
| Create Internal User | Creates an internal user in the provider's domain. |

The requesting application's user-type restrictions still apply. Review the policy for each provider before enabling automatic account creation.

## Application integration

For guidance on registering an application and obtaining tokens from @@erpnet Identity, see the [Developer authentication docs](https://docs.erp.net/dev/auth/overview.html).
