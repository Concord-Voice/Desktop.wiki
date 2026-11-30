Start with what you want to change. If your microphone is quiet, it matters whether *you* sound quiet or someone else does.

## Find a control

| I want to… | Open Settings and choose | What to do there |
| --- | --- | --- |
| Pick the microphone people hear | **Audio & Video → Audio Configuration → Input** | Select the microphone. Press **Test** and speak. If you change its processing, select **Apply** before testing again. |
| Hear a quiet participant | **Audio & Video → Audio Configuration → Output** | Check the selected speakers and Output Volume first. Boost Quiet Users affects what you hear. It cannot turn up your own microphone for a friend. |
| Check my camera before a call | **Audio & Video → Video Configuration** | Select your camera and press **Test**. Press **Stop Preview** when finished. |
| Fix a missing device permission | **About & Updates → System Permissions** | Check the permission for that device. Use the available operating-system action, then return to Concord and test again. |
| Make all controls easier to see | **Accessibility → Display → UI Scale** | Increase the scale. Widen the window if the app limits the applied zoom. **Reset** returns to 100%. |
| Make text larger without enlarging every control | **Appearance → Application Font → Font Size** | Adjust Font Size and inspect the preview. Dyslexic Support under Accessibility can override the selected font. |
| Keep message text out of desktop alerts | **Notifications → Desktop Notifications → Notification Content** | Choose **Sender only** or **Hide all details**. This changes the alert on your screen. It does not change access to the conversation. |
| Read chat without GIFs moving | **Accessibility → Display → GIF Playback** | Select **Hover only**. To prevent automatic loading as well, open **Privacy → Privacy Controls**. |
| Hide a status from selected people | **Privacy → Rich Presence** | Set the Custom Status audience, then review **Exceptions**. The separate Activity History control determines whether the service keeps a record. |
| Sign another device out | **Security → Active Sessions** | Identify the session before you revoke it. Revoking the current session also signs you out here. |
| Change a subscription | **Account → Subscription** | Read the current access card. Billing options depend on this service, your account and the desktop shell. |
| Check which update arrived | **About & Updates → Client Info** | Read **App Version** for the installed shell and **SPA Build** for the interface. Select an update indicator to see the matching action. |

The left side of Settings is a section list. Select a subsection to switch panes, expand it and bring it into view.
To find a word on this wiki page, use your browser's **Find** command. The Desktop Settings pane has no setting-name search box.

## Which connection gets the change?

A connection is the service currently open in the desktop shell. CVNet and a self-hosted service can have separate accounts in the same window.
Check which connection you are using before changing a profile, revoking a session or erasing an account.

| Kind of choice | Where it applies |
| --- | --- |
| Profile, account security and contact choices | The signed-in account on the selected service. Changing your display name there does not rename your account on a different service. |
| Appearance and sidebar organization | Supported values sync through the signed-in account's encrypted preferences. Your own devices can recover them after sign-in. Device-local controls such as Lock Interface stay on that device. |
| Notification pause | Pauses desktop popups and chat sounds on the device. The Do Not Disturb presence status is a separate control. |
| Microphone, camera and screen permission | The operating system grants access to the desktop application. Picking another input in Concord cannot override an OS denial. |
| App updates and hardware acceleration | The installed shell handles binary updates. Changing the hardware acceleration setting requires an app restart and interrupts the current app session. |

Testing a device in one connection can conflict with a call in another. The desktop shell gives capture to one connection at a time.
If a test reports that another connection holds capture, return to that call. Finish there before trying the test in the other connection.

## When a change appears to do nothing

1. Check for the pending-changes panel. Select **Apply** to keep the drafts or **Revert** to discard them.
2. If the button says **Apply & Restart**, finish your call before using it. Hardware acceleration takes effect at startup.
3. If you changed a privacy or account control, read the result in its pane. Some changes save directly or ask you to confirm your identity.
4. Check the destination. Font Size changes text. UI Scale changes the whole interface. Notification Content changes previews. Quiet Hours changes when alerts appear.

## Check the implementation

The renderer owns the section list and opens the matching disclosure when you select a subsection. [Settings destinations](https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/renderer/components/Settings/settingsSections.ts)

Desktop encrypts supported appearance and layout preferences before writing them to your account. A second device can fetch and apply the changes. [Preference sync](https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/renderer/services/system/preferencesSync.ts)

The operating system controls access to the hardware. The microphone test also checks which connection holds capture. [Microphone and output tests](https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/renderer/components/Settings/AudioConfigSection.tsx) · [Permission controls](https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/renderer/components/Settings/SystemPermissionsSection.tsx)

Return to the [full Settings menu](https://github.com/Concord-Voice/Desktop/wiki/Settings) for the guides and current section names.
