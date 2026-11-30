You can send the same way in a text channel and a direct message. The destination matters. Check the channel or conversation name above the composer before you send.

## Send, reply, or correct a message

1. Enter your message in the composer. **Shift + Enter** starts another line.
2. Use **Markdown syntax help** beside the composer if you need the formatting rules.
3. Select **Send message** or press **Enter**.
4. To answer a particular message, open its menu and choose **Reply**. Check the reply preview before you send.
5. To correct your own message, open its menu and choose **Edit Message**. A saved edit shows an edited marker.

Use **Add Reaction** for a quick response. **Copy Text** copies the body you can read. If you need the conversation again later, use **Pin Message** where your permissions allow it. Open the pinned messages panel to find the pin. Removing a pin leaves the message in the conversation.

## Did it actually send?

| What you see | What happened | What to do |
| --- | --- | --- |
| Your text appears immediately | Desktop adds a local copy before it gets a delivery acknowledgment. | Check the message status before sending a second copy. |
| The connection drops | Desktop can queue an outgoing message while its connection is down. | Keep the app open. After reconnection, check the conversation and the message status. |
| **The server has reached its message storage limit.** | The service refused the write. | Save the text and contact the service operator. Send it again after the operator restores capacity. |
| A message is waiting for keys | The app has the encrypted body and still needs a key it can use. | Allow the signed-in device to reconnect. If it persists, report the device, conversation type, and when it started. |

Desktop encrypts a message before it sends the body to the server. It can only search or copy the readable text after it decrypts that message. See [Finding older messages](https://github.com/Concord-Voice/Desktop/wiki/Finding-older-messages) and [How it works](https://github.com/Concord-Voice/Desktop/wiki/How-it-works).

For the exact send and delivery paths, see the [channel sender](https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/renderer/hooks/messaging/useMessaging.ts) and [message actions](https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/renderer/components/Chat/MessageContextMenu.tsx).
