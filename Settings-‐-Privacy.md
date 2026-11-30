Use **Settings → Privacy** to choose who can contact you, what others can see, and which content loads.
Your settings can be a little less social than you are.

Account protection has its own [Security guide](https://github.com/Concord-Voice/Desktop/wiki/Settings-%E2%80%90-Security).

## Privacy Controls

### Protect Concord windows from screen capture

On Windows and macOS, Concord Voice asks the operating system to exclude its main and picture-in-picture call windows from screen captures.
Some capture methods can still record them, so check your share preview before you go live.
This control is unavailable on Linux.

Default is Off.

### Who Can DM You

Choose who can send you direct messages (DMs):

* **No One** - Nobody can start or continue a DM with you while this is selected. Existing conversations stay in your history.
* **Friends** - People you have added as friends can DM you.
* **Friends + Server** - Friends and people in a server you share can DM you.
* **Everyone** - Anyone who can find or otherwise identify your account can try to DM you. Search Visibility below controls whether you appear in ordinary search.

Default is Friends + Server.

### Allow Friends-of-Friends

Turn this on to allow eligible friends of friends to DM you under Friends or Friends + Server.
No One forces this Off. Everyone already permits those messages.
When you share Rich Presence with Friends, this also expands its audience to Friends-of-Friends.

### Auto-Accept Friend Request from Codes

A friend code lets someone request you as a friend when your incoming-request setting allows it. By default, you review and accept that request yourself. Turn on auto-accept if you want eligible code requests accepted for you. No One under Who Can Send You Friend Requests still blocks incoming requests.

You can also choose Auto-Accept when you generate a friend code to share.

Default is Off.

### Who Can Send You Friend Requests

This controls incoming requests. You can still send a request to someone whose settings allow it.
Sharing a friend code does not bypass your incoming-request choice.

* **No One** - Other people cannot send you friend requests, including through a friend code.
* **Mutual Servers** - A shared server, an accepted mutual friend, or a valid friend code can allow a request.
* **Everyone** - Someone who can identify your account can send a request. Search Visibility still controls ordinary search results.

### Require Authentication before purging

When this is on, Concord Voice asks you to authenticate before bulk-purging messages in a DM or group chat.
Repeated single-message deletes and large self-purges in servers can also trigger an identity check.
The check may use multi-factor authentication (MFA) or your password, depending on your account and the server's rules.
This reduces the risk of an account takeover deleting your history. Keep it on if you want that extra check.

Default is On.

### Allow Embedded Content

Turn this on to load link previews and other embedded content in messages. Turn it off to show links as text. In a server, previews load only when both your setting and the server's setting allow them. Either side can turn them off. Moderators with Manage All Messages can also suppress an embed on an individual message. This setting does not apply to KLIPY GIFs or message attachments.

Default is Off.

### Load GIFs from KLIPY automatically

Turn this on to load GIFs automatically through Concord Voice's KLIPY proxy.
Concord Voice forwards the request. KLIPY does not receive your device IP from that GIF request.

Default is On.

### Share GIF personalization with provider
Turn this on to use one ID for GIF browsing and sharing. That ID connects GIFs you share to your Recent list. Concord Voice creates it from the Personalization ID shown below and your account ID. KLIPY receives neither of those original values. Turn this off to use a temporary ID for GIF browsing. It changes about every 30 minutes, and the Recent tab is unavailable. KLIPY can still connect requests that use the same temporary ID.

Default is On.

#### Personalization ID

Think of this as the reset handle for your GIF history. Concord Voice uses it to make the separate ID KLIPY sees.
Rotate it to start a new Recent list. Rotating does not ask KLIPY to delete activity tied to the old ID.

When you turn personalization off, Concord Voice keeps your saved ID on this device.
GIF browsing uses a temporary ID instead. It changes about every 30 minutes.
Turn personalization back on to use your saved ID again.

KLIPY, the GIF service provider, describes its data handling in the [KLIPY Privacy Policy](https://klipy.com/support/privacy-policy).
The app also links it under [About & Updates → Client Info → Third-Party Services](https://github.com/Concord-Voice/Desktop/wiki/Settings-%E2%80%90-About-%26-Updates#third-party-services).

### Search Visibility

Turn on Username search if you want others to find you by username. 
> Note: The Email and Phone number switches do not make accounts searchable at this time. Search Visibility does not override Who Can Send You Friend Requests.

## Rich Presence

Rich Presence lets you choose who sees your activity in Concord Voice.
This includes a server voice session or private call.

### Share Rich Presence

Turn Rich Presence on or off.

Default is On.

### Server Voice

Choose who can see that you are in a server voice channel. Viewers must also be allowed to see that channel. Show details can include the channel and server name.

The default audience is Friends in server.

### Private Call

Choose who can see that you are in a private call: Off, Friends, or Servers. Servers lets people in a server you share see that a private call is happening. Show details can include the participant count for group calls, but never participant names.

Show details defaults to Off.

### Who Can See Your Custom Status

Choose who can see the status you write for yourself.

#### Exceptions

Open **Exceptions**, then **Add exceptions** to exclude people from your current Custom Status audience. A selected group expands into individual accounts when you save.
The server needs those account IDs to stop delivery. The grouping itself stays in the encrypted preference.
A newly excluded viewer receives a clear event for a previously visible status. The exclusions also apply when that viewer reconnects.

## Activity History

Rich Presence controls who sees your current activity. Activity History keeps a separate record of later Custom Status changes.
It does not record encrypted chat history or add older status changes to the record.
Choose the live audience and the stored record separately.

Default is **Off**. Your server must support the feature before you can use it.
The client shows History navigation when it has an available destination.
A server without feature support cannot enable new recording.

### Consent

Before you enable Activity History, read the instance operator's disclosure and confirm your choice.
The server can read this record. Your Rich Presence audience is a separate choice.
If the disclosure changes and consent is required again, recording can pause until you confirm the new disclosure.

### Retention

Choose **7, 30, 90, or 365 days** when the feature is available.
The client may require confirmation or consent when you increase retention.
Use the choices shown for your instance.

### Delete history and turn off

Turning Activity History off deletes its stored record and stops new recording.
**Delete history and turn off** does the same in one explicit action.
Check the result before treating deletion as complete. This control only deletes Activity History.
To erase the account, use [Account → Danger Zone](https://github.com/Concord-Voice/Desktop/wiki/Settings-%E2%80%90-Account#danger-zone).

For data-handling details, read the [Concord Voice Privacy Policy](https://github.com/Concord-Voice/Desktop/blob/main/docs/privacy-policy.md).
