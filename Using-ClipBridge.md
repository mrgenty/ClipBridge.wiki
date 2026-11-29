# Using ClipBridge

## Windows

| Action | How |
|---|---|
| Send the clipboard once | **Send clipboard now** |
| Send automatically on every copy | **Device and synchronization**: turn on automatic sending |
| Receive text from the phone | **Device and synchronization**: turn on receiving. Received text replaces the Windows clipboard. |
| Write a message instead of copying | **Write a message**, then **Ctrl+Enter**. The draft stays in memory (never on disk) until you send it or click **Clear draft**. |

Automatic sending and receiving can be paused independently; manual sending always works.

The transfer status says exactly what happened:
- *Submitted to relay*: the relay accepted the text. This does not confirm delivery.
- *Queued*: the phone is offline or not receiving, so the relay keeps the text (see below).
- *Received*: text from the phone was written to the clipboard.

The interface follows the system language (Italian or English) and theme.

## Android

| Action | How |
|---|---|
| Send the clipboard | **Send clipboard now** in the app |
| Send from another app | Select text, then **Share → ClipBridge** |
| Send from anywhere | Quick Settings tile **Send to PC** (add it from the Quick Settings editor) |
| Send when opening the app | Setting **Send clipboard when opening the app** |
| Type a message | **Write or paste text**, then **Send text** |
| Receive from the PC | Setting **Receive from PC in background**. A notification shows while it runs. Received text replaces the clipboard. |

Android limits how long background services can run. When Android pauses reception, the app tells you and you can turn it on again. Always-on reception without opening the app is not guaranteed.

Each message can contain up to 1 MiB of text.

## Offline delivery

If the other device is offline or has receiving paused, the relay keeps **only the latest** encrypted message for it, for **at most 24 hours**. It delivers the message when that device turns receiving on. A newer message replaces the queued one. The relay cannot read it.

## Local history (optional)

Off by default. When enabled, each device keeps the **last 50** texts it sent or received through ClipBridge, for **at most 7 days**. They are encrypted and stored only on that device (DPAPI on Windows, Android Keystore on Android), never on the relay.

You can copy an entry back to the clipboard, share it (Android) or delete it. **Clear history** deletes everything, and so does turning the option off.

## More than one device

See [[Multiple devices]].
