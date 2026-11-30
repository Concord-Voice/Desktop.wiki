These settings are the real meat and potatoes of Concord Voice. Choose your devices, set the quality of the audio and video you send, and fine-tune the controls if you want more than a few presets. Boost Quiet Users is the exception: it adjusts audio you hear from other people.

Open **Settings → Audio & Video** to find these controls.
If the operating system blocks a device, review [About & Updates → System Permissions](https://github.com/Concord-Voice/Desktop/wiki/Settings-%E2%80%90-About-%26-Updates#system-permissions).

## Device Configuration

Open **Audio Configuration** for Input and Output, or **Video Configuration** for Camera. Use **Test** beside the device before a call. It is much easier to fix a silent mic here than while everyone is waiting for you to say something.

### Input

Input is the microphone other people hear. Default is **System Default**.
Press **Test** and speak at your usual distance. The meter shows the signal *before* the gate, even while the gate blocks transmission.
A peak at 0 dBFS can indicate clipping. Lower the microphone gain and try again. The test uses applied settings.

### Output

Output is the speakers, headphones, or earbuds you hear. Default is **System Default**.
**Output Volume** controls incoming audio from 0% to 200%. Start at 100%. A higher volume can distort a loud signal.

### Camera

Use **Test** to open the local camera preview, then **Stop Preview**. A call on another connection can hold the camera.
Return to that connection before trying to start a competing device test.

Camera is the video other people see when you turn it on, like a webcam (astral projections may vary). Default is **System Default**.

## Audio Configuration

Basic Settings give you a Quality slider and a few useful switches. Advanced Settings keep the same Quality tiers and add controls for the Opus codec, error recovery, and transport.

### Basic Settings

#### Quality

The Quality slider has seven tiers. Moving right raises the audio bitrate ceiling, which gives the encoder more room for detail but uses more bandwidth. Moving left saves bandwidth. Your connection, microphone, and room still matter.

| Tier | Outgoing audio bitrate ceiling | Access |
| --- | ---: | --- |
| Minimum | 16 kbps | Free |
| Low | 32 kbps | Free |
| Moderate | 64 kbps | Free |
| Standard | 96 kbps | Free |
| High | 192 kbps | Premium |
| Hi-Fi | 256 kbps | Premium |
| Studio | 510 kbps | Premium |

Default is **Standard (96 kbps)**. Your plan determines which tiers you can select.

These are base ceilings. When a tier uses FEC, Grant FEC Headroom can raise the audio allowance during packet loss. Advanced Settings let you control it directly.

In Basic Settings, the Minimum, Low, Moderate, and Standard presets use Silence Detection (DTX). High, Hi-Fi, and Studio leave it off.

#### Processing

* **Noise Cancellation** filters background noise so other people hear more of your voice and less of your room. It can also affect sounds you meant to send, such as music. Default is **On**.
* **Echo Cancellation** reduces the sound from your speakers that your microphone picks up and sends back to everyone. Headphones help too. Default is **On**.
* **Auto Gain Control** adjusts your microphone level as you move closer to or farther from it. This can keep your voice more even, but it can also lift background noise during quiet moments. Test it with your own mic and room.
* **Noise Gate** controls whether quiet microphone sounds go through. **Dynamic** is the default. It learns during a call or microphone test. When voice and room noise overlap, it favors letting sound through.
* **Auto Calibrate** and **Manual Calibrate** appear when effective Auto Gain Control is off. These modes use a fixed threshold. **Off** leaves the gate open.

#### Calibrate a microphone

1. Choose **Auto Calibrate**, then **Start calibration**.
2. Stay quiet during the room sample. When prompted, select **Start reading** and read the sample in your usual voice.
3. Select **Done reading** when the control becomes available. Review the suggested threshold. If room noise and voice overlap, the app may offer no recommendation.
4. Select **Use threshold** to add the suggestion to pending settings. Select **Apply**, then test again.

The threshold uses dBFS, the signal level relative to full scale. A value closer to zero takes a louder sound to open the gate.
A keyboard tap can still open it. The gate measures level, not words.

* **Boost Quiet Users** raises incoming audio when someone is too quiet to hear comfortably. When you turn it on, set the Boost Threshold for when the lift should start. This changes what you hear, not what your microphone sends. Default is **Off**.

### Advanced Settings

Advanced Settings keep the Basic controls above. Here is what they add.

#### Quality

The Quality slider still picks one of the seven tiers above. Each tier has its own bitrate ceiling. The controls below let you fine-tune how the client uses that tier. They do not turn the slider into an unlimited bitrate control.

#### Processing

The Processing controls work the same way as in [Basic Settings](#processing).

#### Opus Codec

Concord Voice uses the [Opus audio codec](https://opus-codec.org/) for live audio. These settings affect how it packages and sends your microphone audio.

* **Music Mode** is a Premium option for instruments and other sounds that voice processing might mistake for background noise. It bypasses noise cancellation, echo cancellation, and Auto Gain Control. Your selected Quality tier still sets the bitrate ceiling. Default is **Off**.
* **Adaptive Frame Size (AFS)** lets WebRTC adjust audio packet duration during congestion. Shorter packets can reduce latency, but they add packet overhead. Larger packets use less overhead, but they add delay if a packet goes missing.
* **Frame Size (ptime)** sets packet duration when AFS is off. While AFS is on, this control is unavailable. Its **Default** choice follows your Quality tier: 60 ms for Minimum, 40 ms for Low, 20 ms for Moderate or Standard, and 10 ms for High, Hi-Fi, or Studio. Shorter choices may require Premium.
* **Silence Detection (DTX)** lets Opus send fewer audio packets while you are silent. That saves bandwidth. Your microphone stays active, though the first sound after silence can have a brief transition artifact on some setups. In Basic Settings, the Quality preset also controls DTX.
* **Mic Channel Mode** chooses Mono or Stereo. Mono sends one audio channel and works well for most headsets and desk mics. Stereo can help if your recording setup captures a useful left/right difference. The default follows your Quality tier: **Mono** from Minimum through High, then **Stereo** for Hi-Fi and Studio, unless you choose otherwise.

#### Error Correction & Reliability

* **In-Line Forward Error Correction (FEC)** gives Opus a chance to include recovery information for earlier audio when conditions call for it. Think of it as a safety net for a lost packet, not a second copy tucked into every packet. Recovery uses some bitrate and cannot fix every loss. Default is **On** in Advanced Settings.
* **Grant FEC Headroom** can raise the audio bitrate ceiling when FEC is active and packet loss calls for recovery data. The increase depends on loss and the selected tier. It can reach up to 50% above that tier's base rate.
* **NACK (Retransmission)** asks the server to resend missing audio packets. It can help on a lossy connection, but a resend takes time and may arrive too late for live speech. Default is **Off**.

#### Transport

* **Quality of Service for Audio** asks WebRTC and your network to prioritize outgoing audio. The choices are Off, Low, Default, and High. Default is **Default**.
> The priority is a request, not a hall pass every router must honor. Your operating system, router, or internet service provider (ISP) can ignore or change it. The app may show names from something called [differentiated services code point](https://en.wikipedia.org/wiki/Differentiated_services), or DSCP, such as AF41 or EF, but the codepoint that reaches the network can differ. If you want the technical background, [RFC 8837](https://www.rfc-editor.org/rfc/rfc8837.html) covers DSCP marking for WebRTC.

## Video Configuration

Basic Settings cover camera and screen share. Advanced Settings add controls for congestion, codec choice, bitrate, and transport.

### Basic Settings

#### Camera

* **Camera Preset** sets the resolution and frame rate you aim to send. Your plan determines which presets you can select, and your camera determines what it can capture.
* **Automatic Camera Bitrate** chooses a starting bitrate based on your camera preset. Turn it off to adjust that starting target. Your camera bitrate can change during the call. Default is **On**.

#### Screen Share

* **Resolution** sets the default resolution for a new screen share. Default is **Source**, within your account's limits.
* **Frame Rate** sets the default frames per second (FPS) for a new share. Default is **30 FPS**.
> Available screen-share resolutions and frame rates depend on your display and account. A high-resolution, high-frame-rate picture can still look rough when the connection cannot carry enough detail.

* **Content Type** tells the video encoder what kind of picture you expect. **Auto** leaves the choice to the encoder. **Motion** favors video and animation. **Detail** favors text, code, and sharp edges. You can choose a different type for an individual share. Default is **Auto**.
* **Automatically tune in to screen shares** starts viewing available shares when you join a voice channel. Each share uses bandwidth and decoding work. You can stop viewing one you do not want. Default is **Off**.

### Advanced Settings

Advanced Settings keep the Basic controls above. Here is what they add.

* **Congestion Priority** chooses what your camera preserves when the network struggles. **Balanced** lets WebRTC decide between resolution and frame rate. **Prefer Smooth Video** keeps frame rate by reducing resolution. **Prefer Sharp Details** keeps resolution by reducing frame rate. Default is **Balanced**.

#### Codec & Hardware

In the graphics hardware list, **In use** identifies an active graphics device reported by the system.
The operating system chooses the encoder. This list has no GPU picker. Use active outbound WebRTC stats to confirm whether a call used hardware encoding.
Turning **Hardware Acceleration** on or off requires **Apply & Restart**. Changing the preferred codec alone does not require a shell restart.


This area shows the codecs your device can use and, when available, whether the active outbound path uses hardware or software encoding. The list can change with your device, browser, and call.

* **Enable HDR Encoding** becomes available when Concord Voice detects an HDR display. When enabled, it adds HDR-capable codec profiles to Auto and ranks them ahead of SDR profiles. Turning it on does not by itself make your camera or screen share HDR. Default is **Off**.
* **Video Codec** sets a preference, or you can leave it on **Auto**. Concord Voice considers compatible AV1, VP9, H.264, and VP8 profiles, along with your HDR and hardware preferences. The call's codec floor and the other participants' support can override your preference. Default is **Auto**.
* **Support SVC** allows Scalable Video Coding for AV1 or VP9 when the call supports it. SVC can put a base layer and enhancement layers into one encoded stream. Think of steps on a ladder: a viewer can receive only the steps their connection and device can handle. Turning the switch on allows layered video. It does not force layers in every call. Default is **On**.
* **Support Simulcast** allows up to three quality versions of the same video for H.264 or VP8 when the call permits layers. A viewer can get a version that fits their connection. Sending several versions asks more of your device than a single stream. Default is **On**.
* **Hardware Acceleration** tells Concord Voice to prefer a supported hardware encoder, such as one on your GPU. It can fall back to software when needed. Active outbound WebRTC stats show which path the call actually uses. Restart Concord Voice after changing this setting. Default is **On**.

#### Bandwidth

* **Automatic Bitrate** estimates a screen-share bitrate target from your resolution, frame rate, and codec. Turn it off to enter a manual value. WebRTC can adjust the actual send rate during a share. Changes to the default Resolution, Frame Rate, or Content Type take effect on the next share. Default is **On**.

#### Transport

* **Quality of Service for Camera** asks WebRTC and your network to prioritize outgoing camera video. Default is **Default**.
* **Quality of Service for Screen Share** makes the same request for outgoing screen-share video. Default is **Default**.
> Each control offers Off, Low, Default, and High. As with audio QoS, these are priority hints. A router or internet provider may ignore or change them, so the DSCP names shown in the app are not a guarantee of the marks on the wire. The hall pass still needs someone at the door to honor it.
