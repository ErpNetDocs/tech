# Sign in with Google

Let users sign in to your @@erpnet instance with a Gmail account or a work account whose mailbox is managed by Google Workspace.

## Before you start

- Make sure you can configure a Google Cloud project and edit **Domains** as an @@erpnet administrator.
- Have the @@erpnet ID site address ready. A typical address is `https://example.my.erp.net/id`.

> [!TIP]
> To find the ID site address, open the @@webclientfull in a private window. At the sign-in page, copy the part of the browser address before `/Account/Login`.

> [!NOTE]
> These steps are for adding **Sign in with Google** to your own instance. If users first choose **Sign in with Global ERP.net**, Google is configured on the Global ERP.net ID site. See [Google through Global ERP.net](#global-google-sign-in).

## Set up the application in Google Cloud

1. Open the [Google Cloud console](https://console.cloud.google.com/). Select or create a project, then open **Google Auth Platform**.
2. If the project has no sign-in settings yet, select **Get started**. Enter an app name that your users will recognize, a support email, and a contact email. Under **Audience**, choose who can use Google sign-in.

   - **Internal** for people in your Google Workspace organization.
   - **External** if users outside that organization need to sign in, including users with personal Gmail accounts.

   Review the information, accept Google's policy, and complete setup. For an existing project, review **Branding** and **Audience** before continuing. See [Configure the OAuth consent screen](https://developers.google.com/workspace/guides/configure-oauth-consent).

3. In **Google Auth Platform** > **Clients**, select **Create client**. For **Application type**, choose **Web application** and enter a name such as **ERP.net sign-in**.
4. Under **Authorized redirect URIs**, select **Add URI**. Enter your @@erpnet ID site address with `/signin-google` added to the end. This is the address Google returns users to after sign-in.

   This is the value for the example instance.

   ```text
   https://example.my.erp.net/id/signin-google
   ```

   Replace the example ID site address with your own.

5. Select **Create**. Copy the **Client ID** and save the **Client secret** so you can enter them in @@erpnet.

> [!IMPORTANT]
> Treat the secret like a password and keep it in your organization's secure storage.

See Google's instructions for [creating a web application client](https://developers.google.com/workspace/guides/create-credentials#web-application) and [server-side sign-in](https://developers.google.com/identity/openid-connect/openid-connect).

## ERP.net settings

1. In @@erpnet, go to **Setup** > **Security** > **Domains**. Open the domain marked as default.
2. In **Domain Providers**, add a record and enter these values.

   | Field in @@erpnet | What to enter |
   | --- | --- |
   | **Provider Name** | **Google** (`GOOGLE`) |
   | **Client ID** | Paste the **Client ID** from Google. |
   | **Client Secret** | Paste the **Client secret** from Google. |
   | **Tenant ID** | Leave blank. |
   | **Is Active** | Select this checkbox. |

   Keep **Auto Create Account** at **Not Allowed** if users should have an @@erpnet account before signing in. See [Account creation](index.md#account-creation).

3. Save the record. Restart the @@erpnet ID site so it loads the new provider. If your hosting team manages the site, ask them to restart it.

## Account linking

After the first successful match, @@erpnet recognizes the user by their Google account ID. The link still works if the email address changes on the same Google account. See [External account linking](index.md#external-account-linking).

Google must verify the email address on every sign-in, including when the account is already linked. Use a Gmail address or a mailbox managed by Google Workspace.

## Test sign-in

1. Pick an active @@erpnet test user. For the first sign-in, check that the user's **Email** matches their Google account email and that their **Domain** is the default domain or is blank.
2. Open the @@webclientfull in a private browser window. Select **Sign in with Google** and use the test user's Google account.
3. Confirm that the @@webclient opens under the expected @@erpnet user.

Use the same Google **Web application** registration for @@winclientfull versions that open Google sign-in in the system browser.

<a id="global-google-sign-in"></a>

## Google through Global ERP.net

If your users sign in through **Global ERP.net**, its administrator sets up Google on the Global ERP.net ID site using `https://id.erp.net/id/signin-google` as the authorized redirect URI. Users select **Sign in with Global ERP.net** on your instance and then **Sign in with Google** on the Global ERP.net ID site.

## Troubleshooting

| What you see | What to check |
| --- | --- |
| **Sign in with Google** is missing. | Start with the @@webclient in a regular browser. Check **Is Active**, confirm the provider is on the default domain, and verify that the ID site was restarted. |
| Google reports `redirect_uri_mismatch`. | Compare the address in the error with the **Authorized redirect URIs** on the Google client. Check the host, the ID site path, and the final `/signin-google`. |
| Google says the account is outside the organization. | Check **Audience**. Use an account in the project's Workspace organization when the audience is **Internal**. |
| @@erpnet says Google could not verify ownership of the email address. | Use a verified `@gmail.com` address or a mailbox managed by Google Workspace. @@erpnet requires Google to confirm who controls the mailbox. |
| Google sign-in succeeds, but @@erpnet says no active account is available. | Check the user's **Active** status and **Domain**. If the user has no Google link in **Provider Logins**, check that **Email** matches the verified Google address. |
| A user can't sign in with a replacement Google Workspace account that has the same email address. | The replacement account has a different Google account ID. Verify the user's identity and review the existing Google link in **Provider Logins** before changing it. |
