You remember the words. You might even remember who said them. The part you forgot is which channel it was in.

## Pick where to look

1. Open a text channel or direct message.
2. Open **Search messages**.
3. Enter a word or phrase from the message.
4. In a community server, select **Search all channels in this server** to include other channels you can read.

A search in direct messages stays in the open conversation. If you are looking for something a friend said in a group, open that group first.

## Read the progress line

| What you see | What to do |
| --- | --- |
| **Searching…** | Let the app fetch and decrypt the next group of messages. Matches can appear as it works. |
| **Search older messages** | Select it to keep looking farther back. The date tells you how far the search reached. |
| **Paused to avoid overloading the server** | Leave the search open. It resumes after the countdown. |
| **Search stopped** | Select **Try again** to continue. |
| **Older messages aren't searched, to limit memory use** | Look in one conversation or channel to narrow the search. The app has reached its local search limit. |
| **Searched all messages** | The app reached the end of the history available to this search. |

A partial search can turn up zero matches. Check the progress line before you decide the message is gone.

## If the message still does not turn up

Check which conversation you searched, how far back Desktop looked, and whether your device can read the text. A message outside your visible history cannot produce a readable match. A group chat has its own history, even if the same friend sent the message. See [Keeping and removing messages](https://github.com/Concord-Voice/Desktop/wiki/Keeping-and-removing-messages).

## Where the words go

Your device builds the index from messages it can decrypt. The server handles requests for older history. Your search terms and decrypted results stay on your computer. The app discards the index when its session ends.

See the [search panel](https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/renderer/components/Chat/SearchPanel.tsx) for the status messages and the [search service](https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/renderer/services/messaging/searchService.ts) for the index.
