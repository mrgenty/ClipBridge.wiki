# Security and privacy

ClipBridge assumes that the network and the relay may be hostile. They can observe metadata, block, delay, reorder, duplicate or modify traffic. They cannot read your text or change it without the devices noticing.

## Cryptography in short

- **Pairing**: P-256 ECDH key agreement. A canonical transcript binds the protocol version, channel, relay, both device IDs, both public keys and a salt. The 8-character code you compare (a 40-bit SAS) is derived from that transcript, and the PC stores trust only after you approve it.
- **Session keys**: HKDF-SHA256 derives separate keys for each direction and for pairing confirmation.
- **Messages**: AES-256-GCM. The authenticated data binds version, content type, channel, sender, recipient, message ID, timestamp and sequence number.
- **Replay protection**: a 64-message sliding window (as in IPsec, RFC 4303) and persisted sequence counters. A sequence number is reserved durably before encryption, so a nonce is never reused, even across crashes.
- **Relay access**: each device proves possession of its P-256 key with a fresh ECDSA signature. The invitation carries a one-time admission secret, so learning a channel ID is not enough to take a slot.

Full details: [protocol](https://github.com/mrgenty/ClipBridge/blob/master/docs/PROTOCOL.md) and [threat model](https://github.com/mrgenty/ClipBridge/blob/master/docs/SECURITY_DESIGN.md).

## What is stored where

| Where | What | Protection |
|---|---|---|
| Windows | Device identity, pairings, counters, preferences, optional history | DPAPI for the current Windows user, in `%LocalAppData%\ClipBridge` |
| Android | Device identity, pairings, counters, optional history | Non-exportable Android Keystore keys; excluded from backups |
| Relay | Room and device IDs, public keys, an admission-token hash, timestamps, expiry data and, for an offline device, at most one encrypted message for up to 24 hours | Cannot decrypt messages |

The relay deletes unfinished pairings after 10 minutes and paired rooms after 30 days without use. Removing a pairing on a device does not immediately delete the relay metadata.

## What ClipBridge does not do

- No account, analytics, advertising, crash reporting or telemetry SDK.
- Logs and diagnostics never contain clipboard text.
- Clipboard history is not recorded unless you turn on local history.

## Limits of the guarantee

ClipBridge cannot protect text on a compromised device, from other apps that read the clipboard, or from the operating system. The relay can see IP addresses, timing and message sizes, and it can drop messages. Delivery is best effort.

## Reporting a vulnerability

See [SECURITY.md](https://github.com/mrgenty/ClipBridge/blob/master/SECURITY.md). Please do not open a public issue for security problems.

Privacy policy: https://genty.me/clipbridge/privacy
