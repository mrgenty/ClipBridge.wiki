# Building from source

## Repository layout

| Folder | Content |
|---|---|
| `src/ClipBridge.Protocol` | Cryptography, wire models, pairing transcript, relay authentication (.NET) |
| `src/ClipBridge.Core` | Sync engine, replay protection, feedback suppression, WebSocket client |
| `src/ClipBridge.Windows` | Avalonia desktop app, Win32 clipboard listener, DPAPI storage |
| `android/` | Kotlin and Jetpack Compose app |
| `relay/` | Cloudflare Worker and Durable Objects (TypeScript) |
| `tools/` | `ClipBridge.MockPeer` (phone simulator CLI), `ClipBridge.InteropVerifier` (.NET/Kotlin cross-check) |
| `tests/` | .NET test projects |
| `docs/` | Protocol, architecture, security design, test vectors |

## Prerequisites

- .NET 10 SDK
- Node.js 24 (relay)
- JDK 21, Android SDK platform 37.2 (compileSdk) and build tools; Gradle 9.9 wrapper included. AGP 9.5, Kotlin 2.4.
- Windows 10 2004+ to run the desktop app

## Build and test

```powershell
# .NET: protocol, core, Windows
dotnet test ClipBridge.slnx -c Release

# Relay
cd relay; npm ci; npm test; npm run typecheck; cd ..

# Android: unit tests, lint, debug APK
android\gradlew.bat -p android testDebugUnitTest lintDebug assembleDebug
```

Run the desktop app:

```powershell
dotnet run --project src/ClipBridge.Windows/ClipBridge.Windows.csproj
```

A source build uses a placeholder relay. To connect to a real one, see [[Self-hosting the relay]]. For local development, `npm run dev` in `relay/` starts a relay at `ws://127.0.0.1:8787/ws`, and `ClipBridge.MockPeer` can simulate a phone:

```powershell
dotnet run --project tools/ClipBridge.MockPeer -- pair "<pairing link copied from Windows>"
dotnet run --project tools/ClipBridge.MockPeer -- interactive --show-content
```

## Cross-platform test vectors

`docs/test-vectors/crypto-v2.json` and `malformed-v2.json` are shared by the .NET and Kotlin test suites. Any protocol change must keep both implementations passing the same vectors.

## Releases

- **Windows**: the *Windows Signed Release* GitHub Actions workflow (manual run) builds and signs the EXE and, optionally, the MSIX with Azure Artifact Signing. It needs the `AZURE_*` secrets and variables and the `CLIPBRIDGE_RELAY_URL` secret.
- **Android**: `scripts/Build-AndroidRelease.ps1 -KeyStore <path> [-Apk]` asks for the keystore passwords interactively, builds the signed AAB (and APK) and verifies the signatures.
- Order and checks: [RELEASE_CHECKLIST.md](https://github.com/mrgenty/ClipBridge/blob/master/docs/RELEASE_CHECKLIST.md).

## Contributing

Issues and pull requests are welcome. Keep changes focused, add tests, and never log or persist clipboard text outside the documented features.
