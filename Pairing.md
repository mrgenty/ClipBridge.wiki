# Pairing

Pairing creates the shared keys between one PC and one phone. You do it once per pair of devices, and it takes about a minute.

## Steps

1. **On Windows**: open ClipBridge and click **Pair device** (or **Add device** if a phone is already paired). A QR code appears.
2. **On Android**: open ClipBridge, tap **Scan QR code** (or **Add PC**) and frame the code shown on the PC.
3. **Compare the code**: both screens show the same 8-character code. Check that it matches, then tap **Continue** on the phone.
4. **On Windows**: approve that exact code. The phone then shows *PC paired*.

The code is specific to the phone that scanned the QR code. If it does not match, someone else may have scanned your invitation: do not approve it. Cancel and start again.

## Good to know

- An invitation expires after 10 minutes. Closing the pairing window before approval cancels it.
- If approval is interrupted (network drop, app closed), the phone offers **Resume pairing**. On Windows, **Cancel pairing** discards an unfinished handshake.
- The QR code contains a one-time admission secret for the relay. Do not share screenshots of it.
- Windows can also copy the invitation as a link (**Manual pairing → Copy pairing link**). This is meant for the developer test tool `ClipBridge.MockPeer`.

## Removing a pairing

- Windows: remove the device from the device list and confirm.
- Android: **Remove pairing** on the PC entry.

Removing a pairing deletes its keys on that device. To connect the two devices again, start a new invitation.

## After an upgrade

Upgrades within 1.1.x keep existing pairings. Only the 1.0.0 security release required pairing again, because it rotated the session keys after a nonce-reuse fix.
