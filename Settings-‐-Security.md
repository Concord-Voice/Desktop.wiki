Use **Settings → Security** to protect your sign-in and review your account's sessions.
Audience and content choices have their own [Privacy guide](https://github.com/Concord-Voice/Desktop/wiki/Settings-%E2%80%90-Privacy).
Start with the devices you recognize. A familiar name still deserves a second look if the activity seems wrong.

## Change Password

Enter your current password and your new password twice to change it.
Check the result before using the new password for your next sign-in.

## Multi-Factor Authentication

Multi-factor authentication (MFA) adds another check when you sign in or perform a sensitive action. You can choose from these methods:

* **Hardware key** - A physical security key you have with you. It may ask for a PIN, biometrics, or another local check.
* **Platform authenticator** - A built-in passkey method supplied by your device or operating system. It may ask for a PIN or biometric check.
* **Authenticator app** - An app that generates a time-based one-time password (TOTP), usually a new code every 30 seconds. Scan the QR code during setup, or copy the setup key into your app. Use the current code when you sign in. Save your backup codes somewhere safe in case you lose access to the app.
* **Email** - A weaker option than a security key or authenticator app. Concord Voice requires a stronger method before you can activate email codes.

### Email Additional Settings

* **Recovery only** - Use email codes for account recovery, not ordinary sign-in or sensitive actions.
* **Backup Email** - Set another email address for account recovery if you lose access to the address on your account.

> SMS is marked **Coming soon**. It is not available for enrollment yet.

### Recovery Key

Your recovery key is a last resort for regaining access.
If you lose it along with your other recovery methods, you may lose message history or access to your account.
Store it somewhere safe before you need it.

### Trusted Devices

Choose a device you trust to help recover your account if you are locked out.

### Recovery Circle

Concord Voice splits your encrypted-message private key into shares and encrypts one share for each trusted contact. Choose two to seven contacts, then set how many must help restore the key. At least two are required. No single contact can reconstruct the full key alone.
Desktop currently pauses recovery through an enrolled circle. Use another method in [Recovering your account](https://github.com/Concord-Voice/Desktop/wiki/Recovering-your-account).

## SSO Security

A managed service can offer Apple or Google sign-in. Self-hosted services advertise password sign-in.
These provider settings apply to linked identities. If the account settings fail to load, select **Reload SSO security settings** before changing them.

* **Trust SSO provider verification** - This lets a sign-in through that provider bypass Concord Voice's MFA check. Keep it off unless you have strong MFA on the provider account.

Default is Off.

* **Require SSO for sign-in** - When on, you must sign in through the linked SSO provider rather than with a password.

Default is On if you created your Concord Voice account with Google or Apple. Otherwise, it is Off.

## Active Sessions

Review devices that are signed in to your account. Revoke a session you do not recognize.

### Session Revocation

* **Secure** - Concord Voice asks you to authenticate when you revoke sessions under certain circumstances to reduce account takeover risk.
* **Simple** - Authenticate once, then manage sessions without repeating the check for a short period, which is slightly less protective but still can reduce risk of account takeovers.

> Note: If you revoke your currently active session, Concord Voice will immediately sign you out, requiring you to login again.

### Revoke All Sessions

Revoke every active session with one action. This includes the session you are using now, so Concord Voice will sign you out.

## Past Sessions

Review recent session activity for a device or sign-in you do not recognize.
