# Installation

## Windows

Requirements: Windows 10 version 2004 or newer, or Windows 11 (x64).

| Package | Where | Notes |
|---|---|---|
| **MSIX installer** (recommended) | [Latest release](https://github.com/mrgenty/ClipBridge/releases/latest): `ClipBridge-<version>-win-x64.msix` | Signed. Installs per user, enables desktop notifications and clean uninstall. |
| Standalone EXE | Same release: `ClipBridge-<version>-win-x64.exe` | Signed single file, no installation. |

Both are signed by **GENTILINI MICHELE**. You can check a download against the `.sha256` file next to the MSIX:

```powershell
(Get-FileHash .\ClipBridge-1.1.1-win-x64.msix -Algorithm SHA256).Hash
```

A [winget](https://learn.microsoft.com/windows/package-manager/) package (`MicheleGentilini.ClipBridge`) has been submitted to the community repository. It will be available once approved.

After installation ClipBridge stays in the notification area. Closing the window keeps it running; use **Exit** in the tray menu to quit. **Preferences** can start it at sign-in.

## Android

Requirements: Android 12 (API 31) or newer.

- **Google Play** (recommended): search for *ClipBridge* (package `me.genty.clipbridge`). Updates arrive automatically.
- **APK**: for devices without Google Play, a universal APK is linked from the [project page](https://genty.me/projects#project-clipbridge). It is the same build that Google Play distributes.

Permissions:

| Permission | Why |
|---|---|
| Camera | Only while you scan a pairing QR code. Frames are decoded on the device and never saved or sent. |
| Notifications | To show the status of background reception. |
| Internet | To reach the relay. |

## Next step

Pair the two devices: [[Pairing]].
