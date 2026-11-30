The desktop app can talk to a Concord Voice server that someone runs on their own hardware. You need the server's address from whoever runs it.

## Connect

1. On the sign-in screen, choose **Connect to Self-Hosted Server**.
2. Enter the server address, for example `https://concord.example.com`.
3. If a system dialog asks you to approve the connection, check the address against the one your operator gave you.
4. Once the app opens the connection, sign in or create an account on that service.

CVNet is our hosted service. Each self-hosted service opens in its own view and keeps separate cookies, sign-in information, and keys. A second community on the same service still uses your account there.

The shell remembers approved connections across restarts. If you join a call on another connection, the app asks what to do with the current call. See [How it works](https://github.com/Concord-Voice/Desktop/wiki/How-it-works#when-you-join-voice).

## What the server needs

If the check fails, give this list to the server's operator:

* The address uses `https://`. Plain `http://` works only on this computer through a loopback address, such as `localhost`, `127.0.0.1`, or `[::1]`.
* Your operating system trusts the server's certificate. A public certificate, such as one from Let's Encrypt, works with no extra steps. A private or self-signed certificate works only after you add it to your operating system's trust store. The app does not offer to trust a certificate for you.
* `/api/v1/client/config` and `/api/v1/server/capabilities` answer without a sign-in.

Operators can find server setup in the [Self-Hosted wiki](https://github.com/Concord-Voice/Self-Hosted/wiki).
