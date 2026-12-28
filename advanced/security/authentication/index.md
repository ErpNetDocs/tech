# Authentication

The sign-in options on the @@erpnet ID site depend on your instance settings and the application you open.

| Sign-in method | How to sign in |
| --- | --- |
| [Passkey](passkeys.md) | Select **PIN, face or fingerprint** and confirm on your device or security key. |
| [Password](#passwords) | Enter your username or email and your @@erpnet password. |
| Microsoft Entra ID | Use your Microsoft work or school account. |
| Google | Use your Google account. |
| Global ERP.net | Select **Sign in with Global ERP.net** and use your global account. See [Instance and Global ERP.net passkeys](passkeys.md#global-passkeys). |

Administrators can [set up Microsoft Entra ID](azuread.md) or [set up Google sign-in](google.md) for their instance.

## Passwords

To change your @@erpnet password, go to **Profile** > **Security** > **Password**. If you have forgotten it, select **Account recovery** on the password sign-in page. In either case, choose a password different from your current one.

### Choosing a password

Use **12 to 128 characters**. Try combining several unrelated words into a memorable passphrase, or let a password manager generate a unique password. A phrase made up entirely of lowercase words is allowed.

| Rule | How it works |
| --- | --- |
| Length | Each Unicode code point counts as one character. Spaces between words count. Leading and trailing whitespace counts toward the maximum but does not help you reach the minimum. |
| Characters | You can use spaces, punctuation and Unicode characters, including Cyrillic letters. There is no required mix of uppercase letters, lowercase letters, digits or symbols. |
| Common passwords | @@erpnet checks the entire password against a local list of common passwords, ignoring case and surrounding whitespace. Repeating a single character is also rejected. |
| Predictable variations | Adding a year or punctuation to your login, `ERP.net`, `ERPnet`, `password` or `admin` is insufficient. If your login is an email address, the same check applies to the part before `@`. |

These rules apply when you create, change or reset an @@erpnet password. The strength indicator provides guidance as you type.

### Password policy and standards

The policy follows the guidance in [NIST SP 800-63B-4, section 3.1.1](https://pages.nist.gov/800-63-4/sp800-63b.html#password) and the [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html#implement-proper-password-strength-controls) on allowing passphrases and Unicode, screening common passwords and avoiding mandatory character combinations.

### Sign-in rate limits

If you see **Too many sign-in attempts** on the @@erpnet ID site, wait for the countdown to finish before trying your password again. If **Back to sign-in options** is available, you can select it to use a [passkey](passkeys.md) or an external provider.

| Limit | When it applies |
| --- | --- |
| Account | After **five consecutive incorrect passwords**, you must wait **30 seconds**. Each further incorrect password increases the wait, up to **15 minutes**. Your username and confirmed email share the same limit. |
| IP address | Too many password sign-in attempts from one IP address can temporarily affect everyone sharing it, for example in the same office. |
| ID site | A high volume of password sign-in attempts across the site can temporarily affect all users. |

If the limit applies only to your account, you can still sign in with a different account. Attempts blocked by the account limit do not extend the wait.

A successful password sign-in or a password reset through **Account recovery** clears the failed attempts for your account. The IP address and site limits still apply.

> [!NOTE]
> If users on different networks share the same limit, check whether a reverse proxy or load balancer is passing the original client IP address to the ID site.

## External account linking

When you select **Sign in with Microsoft** or **Sign in with Google** on your instance, @@erpnet first looks for a link to that account. Only active internal users and external community users can sign in.

| Situation | What happens |
| --- | --- |
| Your account has no link yet. | @@erpnet looks for a user whose **Email** matches the address the provider supplies. The user's **Domain** must match the provider's domain or be blank. A successful match creates the link automatically. |
| You sign in again, even on another device. | @@erpnet recognizes the linked account by its unique identifier from the provider. |
| Your linked account's email address changes. | The link still works. Signing in does not update **Email** in @@erpnet. |
| Your provider reassigns your old email address to another account. | The new account cannot use the address to take over your existing link. |
| Your @@erpnet user is inactive. | Sign-in is denied, even if the account is linked. |
| There is no link and no matching user. | The provider's [account creation settings](#account-creation) apply. |

An @@erpnet user can have one Microsoft account and one Google account linked at the same time. Each external account can link to only one user on that instance.

## Account creation

A passkey belongs to an existing account. For external sign-in, **Auto Create Account** determines whether @@erpnet can create a user when no match exists. The default for new providers is **Not Allowed**. You can still link an external account to an existing user with this setting.

| Setting | When there is no matching @@erpnet user |
| --- | --- |
| Not Allowed | Sign-in requires an existing user. |
| Create External User | Creates an external community user. |
| Create Internal User | Creates an internal user in the provider's domain. |

The requesting application's user-type restrictions still apply. Review the policy for each provider before enabling automatic account creation.

### Registration rate limits

When you use **Create new account** on the @@erpnet ID site, two limits apply.

| Limit | When it applies |
| --- | --- |
| IP address | Too many registration attempts from one IP address can temporarily affect everyone sharing it. |
| ID site | A high volume of registration attempts across the site can temporarily prevent new registrations. |

Accepting an invitation is unaffected by these limits.

If you see **Too many registration attempts**, wait a minute before trying again.

## Application integration

For guidance on registering an application and obtaining tokens from @@erpnet Identity, see the [Developer authentication docs](https://docs.erp.net/dev/auth/overview.html).
