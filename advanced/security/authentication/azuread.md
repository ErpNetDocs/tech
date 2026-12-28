# Sign in with Microsoft Entra ID

<a id="azure-authentication"></a>

Let users sign in to your @@erpnet instance with their Microsoft work or school accounts. Microsoft Entra ID was previously called Azure Active Directory (Azure AD).

## Before you start

- Make sure you can register applications in your organization's Microsoft Entra directory and edit **Domains** as an @@erpnet administrator.
- Check that the **SEC01 - Sign in with Microsoft Entra ID** license is installed on the @@erpnet instance.
- Have the @@erpnet ID site address ready. A typical address is `https://example.my.erp.net/id`.

> [!TIP]
> To find the ID site address, open the @@webclientfull in a private window. At the sign-in page, copy the part of the browser address before `/Account/Login`.

<a id="azure-settings"></a>

## Set up the application in Microsoft Entra

1. Open the [Microsoft Entra admin center](https://entra.microsoft.com/). Go to **Entra ID** > **App registrations** > **New registration**.
2. Enter a name such as **ERP.net sign-in**. If the users are in one Microsoft Entra directory, select **Accounts in this organizational directory only**. Select **Register**.
3. On the new application's **Overview** page, copy the **Application (client) ID** and **Directory (tenant) ID**. You'll paste both values into @@erpnet.
4. Go to **Authentication** > **Redirect URI configuration** > **Add Redirect URI**. Select **Web**. Enter your @@erpnet ID site address with `/signin-aad` added to the end. This is the address Microsoft returns users to after sign-in.

   This is the value for the example instance.

   ```text
   https://example.my.erp.net/id/signin-aad
   ```

   Replace the example ID site address with your own and select **Configure**. If you use the same Microsoft registration for multiple @@erpnet instances, add the exact address for each one.

5. On the **Authentication** page, find **Implicit grant and hybrid flows**. Select **ID tokens** and save.

> [!IMPORTANT]
> Microsoft must be able to return an ID token for @@erpnet sign-in to work.

See Microsoft's instructions for [registering an application](https://learn.microsoft.com/en-us/entra/identity-platform/quickstart-register-app) and [adding redirect URIs](https://learn.microsoft.com/en-us/entra/identity-platform/how-to-add-redirect-uri).

## ERP.net settings

1. In @@erpnet, go to **Setup** > **Security** > **Domains**. Open the domain marked as default.
2. In **Domain Providers**, add a record and enter these values.

   | Field in @@erpnet | What to enter |
   | --- | --- |
   | **Provider Name** | **Azure AD** (`AZUREAD`). This is the name used in the @@erpnet setup. |
   | **Client ID** | Paste the **Application (client) ID** from Microsoft Entra. |
   | **Tenant ID** | Paste the **Directory (tenant) ID** from Microsoft Entra. @@erpnet requires the GUID. A tenant domain name such as `contoso.onmicrosoft.com` won't work. |
   | **Is Active** | Select this checkbox. |

   Leave **Client Secret** blank when adding the provider for Microsoft sign-in. For a new provider, keep **Auto Create Account** at **Not Allowed** if users should have an @@erpnet account before signing in. See [Account creation](index.md#account-creation).

3. Save the record. Restart the @@erpnet ID site so it loads the new provider. If your hosting team manages the site, ask them to restart it.

## Upgrading to version 27

On the first successful Microsoft sign-in after the upgrade, @@erpnet automatically links the Microsoft account to the matching @@erpnet user. There is no separate confirmation step.

> [!IMPORTANT]
> The first match depends on the email address Microsoft supplies. If your organization has reassigned an address, check that it belongs to the intended @@erpnet user before that person signs in.

On later sign-ins, @@erpnet uses the **Directory (tenant) ID** and the user's **Object ID** to recognize the Microsoft account, even if Microsoft returns a different email address or no address at all. See [External account linking](index.md#external-account-linking).

## Test sign-in

1. Pick an active @@erpnet test user. For the first sign-in, check that the user's **Email** matches the address Microsoft supplies and that their **Domain** is the default domain or is blank.
2. Open the @@webclientfull in a private browser window. Select **Sign in with Microsoft** and use the test user's Microsoft account.
3. Confirm that the @@webclient opens under the expected @@erpnet user.
4. Open **Provider Logins** on the user's record. For **Azure AD**, the **Provider Key** contains the tenant ID followed by the user's object ID, separated by a colon. Compare both values with Microsoft Entra.

## Troubleshooting

| What you see | What to check |
| --- | --- |
| **Sign in with Microsoft** is missing or disabled. | Check **Is Active**, confirm the provider is on the default domain, verify that the ID site was restarted, and check the instance's **SEC01** license. |
| Microsoft reports a redirect URI mismatch. | Compare the address in the error with the **Web** redirect URI in Microsoft Entra. Check the host, the ID site path, and the final `/signin-aad`. |
| Microsoft rejects the response type. | Check that **ID tokens** is enabled on the **Authentication** page. |
| Microsoft sign-in succeeds, but @@erpnet says no active account is available. | Check the user's **Active** status and **Domain**. Review **Provider Logins** on the user record. If there is no Microsoft link, check that **Email** matches the address Microsoft supplies. |
| A user can't sign in after you recreate their Microsoft account with the same email address. | The replacement account has a different **Object ID**. Verify the user's identity and [check the existing link](#test-sign-in) before changing it. |
