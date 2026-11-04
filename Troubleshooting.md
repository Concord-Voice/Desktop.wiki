Most problems come down to a permission, a device choice, or an old version. Start at the top and work down.

## Nobody can hear me

1. Check that you are not muted or deafened. A server moderator can also mute you, and the voice controls show when they did.
2. Open [Settings → Audio & Video](https://github.com/Concord-Voice/Desktop/wiki/Settings-%E2%80%90-Audio-%26-Video#audio-configuration) and pick the right input device.
3. Open [Settings → About & Updates → System Permissions](https://github.com/Concord-Voice/Desktop/wiki/Settings-%E2%80%90-About-%26-Updates#system-permissions). If **Microphone** is not **Granted**, select **Request** or **Open System Settings**.

## Camera or screen share does not work

Check **Camera** or **Screen Recording** in the same System Permissions list. On macOS, restart Concord Voice after you allow Screen Recording.

## I get no alerts

1. Check **Notifications** in System Permissions.
2. Check [Settings → Notifications](https://github.com/Concord-Voice/Desktop/wiki/Settings-%E2%80%90-Notifications), including Quiet Hours.

## Something looks broken after an update

1. Open [Settings → About & Updates](https://github.com/Concord-Voice/Desktop/wiki/Settings-%E2%80%90-About-%26-Updates#update-settings) and select **Check for Updates**.
2. A failed check does not prove you are current. Compare your version with the [latest release](https://github.com/Concord-Voice/Desktop/releases/latest).

## I cannot connect to a self-hosted server

See [Connecting to a self-hosted server](https://github.com/Concord-Voice/Desktop/wiki/Connecting-to-a-Self-Hosted-Server). Most failures are an `http://` address or a certificate your system does not trust.

## I lost my phone or my authenticator

Sign in with a backup code or another MFA method. Then remove the lost method in [Settings → Security](https://github.com/Concord-Voice/Desktop/wiki/Settings-%E2%80%90-Security#multi-factor-authentication). If you have no method left, use your recovery key. The [Account safety](https://github.com/Concord-Voice/Desktop/wiki/Account-Safety) page covers how to avoid this spot next time.

## Still stuck?

Check the pinned Known Issues list in the [feedback repository](https://github.com/Concord-Voice/Concord-Voice/issues). If your problem is not there, open an issue. Include your app version from **Settings → About & Updates**, your operating system, and what you expected to happen.

Found a security problem? Email security@concordvoice.com instead. Do not open a public issue for it.
