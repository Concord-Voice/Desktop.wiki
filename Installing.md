Install Desktop on Windows, macOS, or Linux. If you already have the app and an update failed, go to [Updates and update problems](https://github.com/Concord-Voice/Desktop/wiki/Updates-and-update-problems).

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
3. Open it from Applications. The release uses code signing and Apple notarization. Opening it from Applications also gives the updater a writable installation.

### Linux

Open a terminal in the download directory. Choose only the command for your package format. The examples use the x64 files from v0.4.1. Substitute the actual file name for another release or architecture.

```bash
# Debian, Ubuntu, Mint
sudo apt install ./concord-voice_0.4.1_linux-x64.deb

# Fedora and other RPM systems
sudo dnf install ./concord-voice-0.4.1-linux-x64.rpm

# AppImage
chmod +x ConcordVoice-0.4.1-linux-x64.AppImage
./ConcordVoice-0.4.1-linux-x64.AppImage
```

## First start

1. Choose where to connect. **Concord Voice** is our hosted service and the default. **Connect to Self-Hosted Server** connects to a server that someone runs on their own hardware. See [Connecting to a self-hosted server](https://github.com/Concord-Voice/Desktop/wiki/Connecting-to-a-Self-Hosted-Server).
2. Create an account, or sign in. Use email and a password, or choose an identity provider that your service offers.
3. Set up multi-factor authentication and save your recovery key. The [Account safety](https://github.com/Concord-Voice/Desktop/wiki/Account-Safety) page explains why, and it is shorter than the explanation you would give your friends after losing your account.

## Updates

The app checks for new versions and updates itself. Each update is checked against our signature before it installs, and an update that fails the check does not install.
To check by hand, or to opt in to pre-release versions, use [Settings → About & Updates](https://github.com/Concord-Voice/Desktop/wiki/Settings-%E2%80%90-About-%26-Updates#update-settings).
