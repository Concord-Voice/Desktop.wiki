Get Concord Voice onto your computer. It takes about two minutes, and most of that is your download speed.

Every file is on the [latest release page](https://github.com/Concord-Voice/Desktop/releases/latest). Pick the one that matches your system.

## Pick your file

| System | Chip | File |
| --- | --- | --- |
| Windows 10 or 11 | Intel or AMD | `ConcordVoice-<version>-windows-x64-Setup.exe` |
| Windows 11 | Arm | `ConcordVoice-<version>-windows-arm64-Setup.exe` |
| macOS | Apple silicon (M1 and later) | `ConcordVoice-<version>-macos-arm64.dmg` |
| macOS | Intel | `ConcordVoice-<version>-macos-x64.dmg` |
| Debian, Ubuntu, Mint | x64 or arm64 | `concord-voice_<version>_linux-<arch>.deb` |
| Fedora, RHEL, openSUSE | x64 or arm64 | `concord-voice-<version>-linux-<arch>.rpm` |
| Any other Linux | x64 or arm64 | `ConcordVoice-<version>-linux-<arch>.AppImage` |

Not sure which Mac you have? Open the Apple menu, choose **About This Mac**, and look at **Chip**. "Apple M" means arm64. "Intel" means x64.

The `.zip`, `.yml`, and `.sig` files on the release page are for the app's own updater. You do not need to download them.

## Install

### Windows

1. Run the `Setup.exe` file.
2. Follow the installer. It puts Concord Voice in your Start menu.

### macOS

1. Open the `.dmg` file.
2. Drag **Concord Voice** into **Applications**.
3. Open it from Applications. The app is signed and notarized by Apple, so macOS opens it without a warning.

### Linux

Use the package your system knows. Replace the file name with the one you downloaded.

```bash
# Debian, Ubuntu, Mint
sudo apt install ./concord-voice_<version>_linux-x64.deb

# Fedora and other RPM systems
sudo dnf install ./concord-voice-<version>-linux-x64.rpm

# AppImage
chmod +x ConcordVoice-<version>-linux-x64.AppImage
./ConcordVoice-<version>-linux-x64.AppImage
```

## First start

1. Choose where to connect. **Concord Voice** is our hosted service and the default. **Self-Hosted** connects to a server that someone runs on their own hardware. See [Connecting to a self-hosted server](https://github.com/Concord-Voice/Desktop/wiki/Connecting-to-a-Self-Hosted-Server).
2. Create an account, or sign in. You can use email and a password, or sign in with Apple or Google.
3. Set up multi-factor authentication and save your recovery key. The [Account safety](https://github.com/Concord-Voice/Desktop/wiki/Account-Safety) page explains why, and it is shorter than the explanation you would give your friends after losing your account.

## Updates

The app checks for new versions and updates itself. Each update is checked against our signature before it installs, and an update that fails the check does not install.
To check by hand, or to opt in to pre-release versions, use [Settings → About & Updates](https://github.com/Concord-Voice/Desktop/wiki/Settings-%E2%80%90-About-%26-Updates#update-settings).
