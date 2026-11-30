When two people have different-looking apps, first compare **App Version** and **SPA Build** under **Settings → About & Updates**. Those identify two things that can change on different schedules.

| Where you connected | Where the interface comes from |
| --- | --- |
| Self-hosted service | The installed Desktop app supplies the interface. Update the app for a newer bundled interface. |
| CVNet with a compatible hosted interface | The shell can load the CVNet interface. The visible interface can change between installer releases. |
| CVNet during a temporary interface failure | For eligible failures, Desktop tries a verified local cache, then the bundled interface. A fallback can look different. |

## Check an update

1. Open [About & Updates](https://github.com/Concord-Voice/Desktop/wiki/Settings-%E2%80%90-About-%26-Updates#update-settings).
2. Use **Check for Updates** and read the result.
3. If the check fails, compare your installed version with the [published Desktop releases](https://github.com/Concord-Voice/Desktop/releases).
4. Check whether you opted into pre-release updates before comparing version numbers with another user.

On macOS, run the app from **Applications**. If it is still open from the mounted disk image, finish the installation first. On other platforms, choose the installer or package for your system and architecture. See [Installing](https://github.com/Concord-Voice/Desktop/wiki/Installing).

## If Desktop refuses an update

The release process builds Desktop artifacts, verifies their provenance, signs them, then publishes the signed files. Desktop checks Windows installer signatures and detached Linux signatures. macOS uses platform code signing and notarization.

A signature warning means the app could not establish trust in that update. Follow the banner's instructions. Use the official release page if a fresh installer is needed. Keep the warning text and both version identifiers for a support report.

**Update Log → Copy Path** copies a local file path. It does not send the log to us. Review the log before sharing relevant lines. See the [release procedure](https://github.com/Concord-Voice/Desktop/blob/main/docs/release.md) and [update verifier](https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/main/updater.ts).
