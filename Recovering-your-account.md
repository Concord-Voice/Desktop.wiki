First work out which problem you have. A password opens an account. A second factor proves the sign-in. A recovery key or an eligible trusted device can restore access to encrypted history. An email code by itself does not do all three jobs.

## If you lost a second factor

Use another sign-in method offered on the challenge, or a saved backup code when that option appears. Once you are back in, open **Settings → Security** to replace the lost factor and review active sessions. Keep a working sign-in method until you have tested the replacement. See [Account safety](https://github.com/Concord-Voice/Desktop/wiki/Account-Safety).

## If you forgot your password

1. Open account recovery from sign-in and enter the email address for the account.
2. Enter the recovery code from that inbox in the same recovery flow.
3. Use your saved recovery key when prompted. The field accepts it with or without dashes.
4. If an eligible trusted device is available, you can instead choose **Recover from trusted device**.
5. Complete the prompts to set your new password.

### Approve a trusted-device request

Open the request on your trusted device. Compare all eight groups displayed on the two devices directly. Confirm only if every group matches and you started this recovery. If the groups differ or you cannot compare them, cancel and start a fresh request.

If you receive an approval you never requested, decline it. Never send someone your recovery key, comparison groups, or sign-in codes so they can “check” them for you.

### If the recovery screen warns about losing history

Stop before you confirm a reset that discards encrypted history. Check your saved key and eligible trusted devices first. The reset warning means what it says. A later password change cannot reconstruct discarded keys.

The current recovery screen says **Recovery Circle recovery is temporarily paused** when it detects an enrolled circle. An existing circle is not a working recovery route in that screen. Use an available method it offers. See [the recovery flow](https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/renderer/components/Auth/AccountRecovery.tsx) and [device approval](https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/renderer/components/Auth/RecoveryApprovalModal.tsx).
