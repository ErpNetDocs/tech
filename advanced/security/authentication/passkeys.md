# Sign in with a passkey

A passkey lets you sign in to @@erpnet with your device PIN, face, fingerprint or a security key. You can keep using your other sign-in methods.

If you already have a passkey, select **PIN, face or fingerprint** on the @@erpnet ID site. Choose your account if prompted and confirm on your device.

![The PIN, face or fingerprint option on the sign-in page](pictures/passkey-sign-in.svg)

To [create your first passkey](#create-a-passkey), sign in another way.

## Before you start

- Use an active @@erpnet account and a browser that supports passkeys. Open the ID site over HTTPS with JavaScript enabled.
- Set up a screen lock on your device or use a compatible security key.
- Check which account and site you're using. Your instance and [Global ERP.net](#global-passkeys) use separate passkeys.

Your device, password manager or security key stores the passkey. @@erpnet uses a public key to verify your sign-in and never receives your PIN or biometric data. See the [FIDO Alliance guide to passkeys](https://fidoalliance.org/passkeys/) for more about FIDO2 and WebAuthn.

## Create a passkey

### When you sign in

After you sign in, you may see **Sign in faster next time** or **Sign in faster on this device**. Setup is optional. Select **Maybe later** to continue to the application without creating a passkey.

![The sign-in offer with Create a passkey and Maybe later](pictures/passkey-offer.svg)

1. Check the account shown and select **Create a passkey** or **Add another passkey**.
2. Choose where to save the passkey if your device asks. Follow the prompts to confirm your identity.
3. When you see **Your passkey is ready**, check or clear **Ask for my passkey first in this browser** to control the [automatic prompt](#ask-for-a-passkey-first).
4. Select **Continue** to return to the application.

### From your profile

1. In the @@webclientfull, select your profile picture, then **View profile**.
2. Go to **Security** > **Passkeys**.
3. Select **Create a passkey**. If you already have an active passkey, select **Add a passkey** (**+**) in the toolbar.
4. If prompted, select **Sign in again** and use the same account. If the ID site opens a setup page, select **Create a passkey** there.
5. Follow the prompts on your device. Check that the new passkey appears in the list.

![Security > Passkeys in Profile with the Create a passkey button](pictures/passkey-profile.svg)

## Use a passkey on another device

Select **PIN, face or fingerprint** and choose an option offered by your browser.

- If your **password manager** syncs passkeys, choose the saved passkey on either device.
- To use your **phone**, choose the option to use another device. Scan the QR code with your phone and confirm the sign-in there.
- To use a **security key**, connect it and follow the prompts.

## Ask for a passkey first

Your browser can ask for your passkey as soon as the sign-in page opens. Confirm on your device or cancel to choose another sign-in method.

Signing out or signing in another way normally turns off the prompt. Signing in with a passkey turns it back on unless you explicitly turned it off.

To change this setting for the current browser, go to **Profile** > **Security** > **Passkeys** and turn **Use passkeys by default** on or off. You can do this without creating another passkey.

> [!NOTE]
> The switch appears only if you have an active passkey and both Profile and the ID site use the same protocol, host and port.

## Manage your passkeys

Open **Profile** > **Security** > **Passkeys**.

| Action | Steps |
| --- | --- |
| Identify a passkey | Select its name or **View details** to see the provider, creation date and last use. |
| Rename a passkey | Select **Rename**, enter a name you recognize, such as **Office security key**, and select **Save**. |
| Deactivate a passkey | Select **Deactivate**, sign in again if asked, then check the account and passkey name before selecting **Deactivate** to confirm. |
| Review past passkeys | Expand **Deactivated passkeys**. |

> [!IMPORTANT]
> Deactivation is permanent and stops that passkey from working on every device, including synced copies. Before deactivating your last passkey, make sure you can sign in another way. You can remove the saved copy separately from your device or password manager.

<a id="global-passkeys"></a>

## Instance and Global ERP.net passkeys

A passkey created on `example.my.erp.net` works for that instance. To use a passkey created on `id.erp.net`, select **Sign in with Global ERP.net** on your instance, then **PIN, face or fingerprint** on the Global ERP.net ID site.

If Global ERP.net offers to create a passkey, it belongs to your global account. Your instance skips its own offer during that sign-in.

## Frequently asked questions

### Why didn't I get an offer?

You can [add a passkey from Profile](#from-your-profile) without waiting for an offer. The ID site skips the offer if you use a passkey, if you are already signed in or if the application requires a fresh sign-in.

Two time limits apply to the same account in the same browser.

- After showing the offer, the ID site waits **30 days** before offering again, even if you close the page. Deactivating your last passkey in this browser also starts this waiting period.
- After you create or use a passkey, the ID site skips offers for up to **365 days** while you have an active passkey.

### Why am I offered another passkey when I already have one?

Your browser may have no record of you using a passkey, even if your password manager has synced it. If your existing passkey works here, select **Maybe later**.

### Why do I see the sign-in option when I have no passkey here?

You might have a passkey on a phone or security key. If you haven't created one yet, cancel the prompt and use another sign-in method.

### Can I still use my password, Microsoft or Google?

Yes, if your account and application allow them. You can start setup from Profile after signing in with Microsoft or Google. If the ID site can't confirm a recent sign-in, it may ask you to sign in again using a different method.

### What if I lose my device?

Sign in with another passkey or another available method, then deactivate the lost device's passkey in Profile. If you can't sign in, see [Account recovery](https://info.erp.net/information/erp-net-id/account-recovery.html) or contact your administrator.

### Why does my browser still offer a deactivated passkey?

Your device or password manager still has a saved copy. Sign in another way and remove the old entry where you saved it.
