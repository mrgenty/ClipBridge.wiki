# Troubleshooting

### "Pairing failed" right after approving on Windows

This was a bug in Windows 1.1.0 when adding a new device. Update to **1.1.1** or later.

### The phone says "This is not a valid ClipBridge pairing QR code"

Scan the QR code shown by ClipBridge on the PC, not another code. If the invitation expired (10 minutes), start a new one on the PC.

### The codes on the two devices do not match

Do not approve. Someone else may have scanned your invitation. Cancel on the PC and start a new pairing.

### Text sent from the phone does not arrive on the PC

- Check that **receiving** is on in ClipBridge on the PC, and that the app is running (tray icon).
- If the phone showed *Queued*, the text is delivered when the PC reconnects with receiving on, within 24 hours. Only the latest queued text is kept.
- *Submitted to relay* does not confirm delivery. If the PC was offline for more than 24 hours, send again.

### Text sent from the PC does not arrive on the phone

- Turn on **Receive from PC in background** on the phone, or open the app.
- Android may pause background reception after a while. The app shows *Android paused background reception*; turn it on again.
- Check that notifications are allowed for ClipBridge, so you can see whether reception is running.

### "Saved pairing is unavailable" on Android

The encrypted pairing state could not be read (for example after restoring the phone). Tap **Reset pairing** and pair again with a new QR code.

### "This pairing uses an unsupported relay" on Windows

The saved pairing was made with a different relay than the one this build uses. Remove the device and pair again.

### The history was cleared by itself

If the encrypted history file cannot be read, ClipBridge discards it and tells you. Synchronization is not affected.

### Still stuck?

Open an [issue](https://github.com/mrgenty/ClipBridge/issues) with your app versions, Windows and Android versions, and what the status line shows. Never include clipboard content or QR codes.
