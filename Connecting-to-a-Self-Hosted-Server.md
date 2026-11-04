The desktop app can talk to a Concord Voice server that someone runs on their own hardware. You need the server's address from whoever runs it.

## Connect

1. On the sign-in screen, choose **Self-Hosted**.
2. Enter the server address, for example `https://concord.example.com`.
3. The app checks the server before it sends anything else. If the check passes, sign in or create an account on that server.

Our hosted service stays the default. Each server keeps its own sign-in and encryption keys on your device, stored apart from every other server's.

## What the server needs

If the check fails, give this list to the server's operator:

* The address uses `https://`. Plain `http://` works only for `localhost`.
* Your operating system trusts the server's certificate. A public certificate, such as one from Let's Encrypt, works with no extra steps. A private or self-signed certificate works only after you add it to your operating system's trust store. The app does not offer to trust a certificate for you.
* `/api/v1/client/config` and `/api/v1/server/capabilities` answer without a sign-in.

Operators can find server setup in the [Self-Hosted wiki](https://github.com/Concord-Voice/Self-Hosted/wiki).
