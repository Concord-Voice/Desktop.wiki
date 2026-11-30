You can organize a community from the desktop app even if someone else runs its service. Your role determines which controls appear. Managing a community and managing the host machine require different access.

## Set up the community

1. Open **Add a Server** and choose the create option.
2. Give the server a name. After creation, open the server menu and choose **Server Settings** to manage its profile.
3. Open the channel list menu. Select **Create Category** to group channels, or **Create Channel** to add a place to talk.
4. Open the server menu and choose **Invite to Server**. Review the invite limits before sharing the code.

## Decide who can do what

Use **Server Settings** to manage roles. The hierarchy lists the highest rank first. Give each role the permissions its members need. In the member's menu, use **Assign Role** to apply a role you can manage.

To change one channel, open its menu and choose **Channel Permissions**. Select the role or member that needs the exception. Set the permission in that override and save it. An inherited setting leaves the decision to the existing permission rules. An explicit allow or deny changes the behavior for that target. Reopen the channel permissions to check the saved values.

Some settings require a fresh identity check. If the service refuses a change, read its response before editing another role. The Desktop changelog lists a correction to voice override editing under **Prerelease** after v0.4.1. That correction limits displayed and saved overrides to permissions valid for the channel type. Check the installed version before expecting the corrected list. See the [Desktop changelog](https://github.com/Concord-Voice/Desktop/blob/main/CHANGELOG.md).

## Handle a disruption

| Goal | Action |
| --- | --- |
| Pause one member's participation | Open their member menu and choose **Timeout** and a duration. **Remove Timeout** lifts it early. Their membership remains. |
| Remove a member from the community | Choose **Kick** when your role permits it. Read the confirmation, including any separate purge choice. |
| Prevent a removed member from coming back | Review **Ban** in the member menu. Verify the account before confirming. |
| Clean up messages | Choose **Purge Messages** in the relevant context. Confirm its scope, range, and pinned-message behavior. |
| Quiet a participant's audio | Read the voice controls carefully. Changing another listener's local volume and server moderation have different audiences. |

A timeout leaves a person in the community. That can still count as a shared server for friend requests. See [Friends, groups, and invites](https://github.com/Concord-Voice/Desktop/wiki/Friends-groups-and-invites) and [Keeping and removing messages](https://github.com/Concord-Voice/Desktop/wiki/Keeping-and-removing-messages).

For implementation details, see [server settings](https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/renderer/components/Servers/ServerSettingsPage.tsx), [permission overrides](https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/renderer/components/Permissions/OverridePanel.tsx), and [member actions](https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/renderer/components/Members/MemberContextMenu.tsx).
