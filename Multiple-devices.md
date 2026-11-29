# Multiple devices

Since 1.1 a PC can pair with **up to 8 phones**, and a phone with **up to 8 PCs**.

- **Windows**: **Add device** under *Device and synchronization*.
- **Android**: **Add PC** in *Paired PCs*.

Every pairing is independent, with its own keys, counters and relay room. Removing one device does not affect the others.

## Forwarding

Text received from one device is passed on to the others. For example, with one PC and two phones: phone A sends a text, the PC writes it to its clipboard, then the PC sends it to phone B.

Text identical to the current clipboard is not written again. This stops forwarding loops, for example when 2 PCs and 2 phones are all paired with each other.

## Settings

In this version, automatic sending and receiving are global switches, not per device. A manual send, a share or an automatic send goes to every paired device.

## Upgrading from 1.0

On the first start of 1.1, an existing single pairing is migrated automatically, counters included. You do not need to pair again.
