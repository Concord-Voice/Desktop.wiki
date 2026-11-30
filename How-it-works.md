You can open a chat, search last week's messages, and join a call in the same window. Those three actions take different routes.

## When you send a message

Your device encrypts the message body before it sends anything to the chat server. The server uses the channel or conversation ID to deliver the encrypted message. Each recipient's app uses the right key for that message to read it.

The moment you select Send, your app adds a local copy to the conversation. The app can show your message before the server confirms delivery. If delivery fails, check the status on the message. Seeing your own words on screen does not tell you whether your friend received them.

## When you search

Your device searches text it can decrypt. It can ask the server for more encrypted history, one group of messages at a time. Your search words stay on your device. The app keeps the search index in memory, so reopening the app can mean fetching the same history again.

The progress line tells you how far back the app looked. If you want to find something from January, a search that reached May still has work to do. See [Finding older messages](https://github.com/Concord-Voice/Desktop/wiki/Finding-older-messages).

## When you join voice

The chat service first checks whether you can join. It gives the app the information it needs to reach the media service. The media service forwards encrypted WebRTC streams to other people in the room. Their devices decrypt what they hear and see.

If you already have a call on another connection, a system dialog names the two connections. Choose **Stay** to keep talking where you are. Choose **Join** to leave that call and start the other one. The people in the first call see you leave.

## Why About shows two versions

**App Version** identifies the installed program, including Electron and native features such as application audio capture. **SPA Build** identifies the interface it loaded. CVNet can deliver a compatible interface between desktop releases. Self-hosted connections use the interface in the installed app.

When you report an interface problem, include both versions and say which service you used. See [About & Updates](https://github.com/Concord-Voice/Desktop/wiki/Settings-%E2%80%90-About-%26-Updates) to find them.

For an overview of the shell, key handling, network paths, and interface delivery, read the [Desktop architecture](https://github.com/Concord-Voice/Desktop/blob/main/docs/architecture.md). For individual flows, see the [message sender](https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/renderer/hooks/messaging/useMessaging.ts), [voice service](https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/renderer/services/voice/voiceService.ts), and [interface loader](https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/main/spaLoader.ts).
