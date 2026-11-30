A screenshot you attach to a public bug report is a copy you chose to share. Chat encryption protects the original conversation. Check what is visible in the screenshot before you post it.

## What each party can see

| Who | What to expect |
| --- | --- |
| A recipient with the conversation key | Their device can decrypt the message and show its contents. They can copy what they can read. |
| Your service operator | The service routes and stores encrypted content. It needs information such as membership, message timing, and attachment size to operate. |
| A provider you use inside Desktop | A feature such as GIF search makes a request to its provider. Review its privacy controls before using it. |
| Someone reading a feedback issue | They can see the description and material you submit to that issue. Leave private messages and account credentials out. |

CVNet and an independently operated self-hosted service have different operators. If you joined someone else's service, ask that operator about its hosting, retention, backups, and privacy policy. The [Concord Voice privacy policy](https://github.com/Concord-Voice/Desktop/blob/main/docs/privacy-policy.md) explains which Concord-operated services it covers.

## Choose the right control

* **Limit new contact** - Change who can send you requests and direct messages under [Privacy](https://github.com/Concord-Voice/Desktop/wiki/Settings-%E2%80%90-Privacy). A new rule for friend requests leaves earlier pending requests in place.
* **Remove a conversation from your list** - Use [Hide thread](https://github.com/Concord-Voice/Desktop/wiki/Keeping-and-removing-messages). Other people keep their access.
* **Delete activity history** - Use the Activity History controls. They concern recorded activity, such as usage history. Your account and message history are separate.
* **Erase your account** - Read the impact in **Settings → Account → Danger Zone**. Review every community you own that has other members. Transfer ownership before erasure if that community should continue. The screen also describes consequences for direct conversations. Account erasure is irreversible. See [Account](https://github.com/Concord-Voice/Desktop/wiki/Settings-%E2%80%90-Account).
* **Report a software problem** - Give the app version, interface build, operating system, connection type, and steps that show the problem. Use the [Feedback repository](https://github.com/Concord-Voice/Feedback/issues).
* **Report a suspected security vulnerability** - Use the private reporting route in the [security policy](https://github.com/Concord-Voice/.github/blob/main/SECURITY.md). Keep sensitive evidence out of public issues.

## Find the documents behind these choices

Open **Settings → About & Updates** to read the legal and attribution documents that ship with your build. Use the [terms of service](https://github.com/Concord-Voice/Desktop/blob/main/docs/legal/terms-of-service.md) for account terms and the [privacy policy](https://github.com/Concord-Voice/Desktop/blob/main/docs/privacy-policy.md) for data requests. For maintainers, the [Desktop threat model](https://github.com/Concord-Voice/Desktop/blob/main/docs/threat-model.md) explains which protections Desktop provides and which assumptions they depend on.
