Do you want the thread off your screen, old messages out of your own history, or messages gone from the conversation? Read the confirmation before choosing. These actions have different audiences.

| Action | Who or what changes |
| --- | --- |
| **Hide thread** in a direct message | Removes the thread from your list. A new message makes it reappear. |
| **Clear history for me** | Permanently clears earlier history from your view. Other participants keep theirs and receive no notification. |
| **Leave group** | Ends your membership in the group and your access to its messages and keys. |
| **Delete message** | Removes the selected message from the conversation if the service allows it. |
| **Purge Messages** | Removes messages within the scope and time range the confirmation names. Your role affects that scope. |
| **Message expiration** | Sets a timer for messages. Applying the timer to existing history can cause older messages to disappear. |

## Keep a pin when it matters

Pinning makes a message easier to find. Retention depends on the operation, the service's capabilities, and the selected options. For example, a newer service can keep pinned messages when you clear your DM history. Trust the **Pinned messages stay in the chat** notice when it appears. Older services can hide pinned history too.

## Set a message timer

Open the expiration control for the conversation or channel you manage. Choose the retention window. Check whether the change applies only to new messages or also to existing messages. Review the pinned-message choice. Confirm after you have checked both the dates and the scope.

If the editor says it is processing existing messages, wait for that operation to finish. Changing the timer again can affect another set of messages.

## Purge a range

1. Open **Purge Messages** from the relevant channel or server menu when available.
2. Read the scope in the dialog. It can cover only your messages or include other members' messages.
3. Choose the time range. **All messages** has no time limit.
4. Check the dialog's pinned-message explanation and any option to include pins.
5. Complete the confirmation or identity check that the service requests.
6. Read the result. If it reports partial completion, check the remaining history before trying again.

See [DM thread removal](https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/renderer/components/DirectMessages/DMThreadRemovalDialog.tsx), [the expiration editor](https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/renderer/components/Expiration/MessageExpirationEditor.tsx), and [purge results](https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/renderer/components/Purge/PurgeResult.tsx).
