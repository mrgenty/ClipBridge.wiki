# ClipBridge

ClipBridge synchronizes text between **Windows** and **Android**: copy on the PC, paste on the phone, and the other way round. Text is **end-to-end encrypted** on the devices. The relay in the middle only forwards ciphertext it cannot read. No account, no ads, no telemetry.

## Start here

| I want to… | Page |
|---|---|
| Install the apps | [[Installation]] |
| Connect my phone to my PC | [[Pairing]] |
| Learn what the apps can do | [[Using ClipBridge]] |
| Pair several phones or PCs | [[Multiple devices]] |
| Know what is stored and where | [[Security and privacy]] |
| Fix a problem | [[Troubleshooting]] |
| Run my own relay | [[Self-hosting the relay]] |
| Build from source or contribute | [[Building from source]] |

## How it works

```
 Windows PC                 Relay (Cloudflare Worker)           Android phone
+--------------+  cipher   +--------------------------+  cipher  +--------------+
| ClipBridge   | --------> | routes envelopes, cannot | -------> | ClipBridge   |
| keys stay    | <-------- | decrypt them             | <------- | keys stay    |
| on the PC    |           +--------------------------+          | on the phone |
+--------------+                                                 +--------------+
```

1. The PC shows a QR code and the phone scans it.
2. Both devices show the same 8-character code, and you approve it on the PC.
3. From then on, text is encrypted with keys that only the two devices know (P-256 ECDH, HKDF-SHA256, AES-256-GCM).

## Current version

- Windows **1.1.1**, Android **1.1.0**, relay **1.1.0**. See the [releases](https://github.com/mrgenty/ClipBridge/releases) and the [release notes](https://github.com/mrgenty/ClipBridge/blob/master/docs/RELEASE_NOTES.md).
- Privacy policy: https://genty.me/clipbridge/privacy
