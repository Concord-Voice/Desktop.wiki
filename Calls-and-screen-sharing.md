In a call, three things can look like the same problem. Your microphone captures your voice. A screen share sends a picture. **Stream Audio** determines whether the share carries sound from your computer.

## Start or answer a call

Select a voice channel in the channel panel to join it. For a direct call, open the direct conversation and use its call control. On an incoming call, choose **Accept call** or **Decline call**.

If another service already has your microphone, a system dialog names both connections. **Stay** keeps the existing call. **Join** ends it and joins the new one. Simply viewing another connection does not move the call. Use **Leave Voice** when you finish.

## Send the right sound

1. In voice controls, select **Share Screen**.
2. Choose **Screens** for a whole display or **Windows** for one window.
3. Select a source. Read the **Stream Audio** description for that source before you enable it.
4. Review the quality choices and start the share.

| Source and system | What the audio control means |
| --- | --- |
| Whole screen on supported Windows or macOS | **Desktop** sends the computer's sound. It can include apps on other displays. |
| Window on Windows or macOS with application capture available | **App** sends sound from the selected application. |
| Window where Desktop cannot capture application audio | **Off** keeps the share silent. Choose a whole screen only if you intend to share all computer sound. |
| Screen or window on Linux | Desktop can share the picture. Screen audio is unavailable. |
| Any source with **Stream Audio** off | The picture can still go out. Your microphone keeps its own mute state. |

If you switch sources, read the audio label again. Start with a window and the audio switch off when you only need someone to see an error message. [Screen audio policy](https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/renderer/utils/policy/screenAudioCapability.ts).

## Watch a share or talk alongside it

Select **Tune In** on a screen share to watch it. **Tune Out** stops watching that share. If you reach the displayed maximum, tune out of one before opening another. With multiple shares tuned in, use the previous and next controls in focus view to switch between them. A supported remote share also offers picture-in-picture. You can adjust the share volume separately from the speaker’s voice. Use **Show Text Chat** to open the conversation alongside voice.

Use **Start Video** for your camera. If the camera works in one call but another room cannot display it, check that room's codec message under **Settings → Audio & Video**. Desktop compares local codecs with the ones the room advertises. Settings also lets you choose default screen-share capture quality. The share picker can override it for one share. See [Audio & Video](https://github.com/Concord-Voice/Desktop/wiki/Settings-%E2%80%90-Audio-%26-Video).

## Why a thumbnail can look softer

When several video layers are available, Desktop requests a layer that fits the tile. A thumbnail asks for a smaller layer than a focused view can request. A background window or a busy video decoder can lower the request further. Try a focused view in the foreground before asking the sender to change their camera. The result still depends on the layers the sender and room provide. See the [receiver layer policy](https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/renderer/services/voice/remoteVideoLayerPolicy.ts).

For a missing input or permission, start with [Troubleshooting](https://github.com/Concord-Voice/Desktop/wiki/Troubleshooting#nobody-can-hear-me). For implementation details, see the [share picker](https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/renderer/components/Voice/ScreenSharePicker.tsx) and [voice service](https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/renderer/services/voice/voiceService.ts).
