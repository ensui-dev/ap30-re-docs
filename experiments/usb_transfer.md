# Why copying over USB is slow

**Question:** the player has fast USB, up to 480 Mbit/s, and its storage reads at 11 to 17 MB/s in pieces of 16 to
64 KiB. How much reaches the computer?

**Answer:** about **4 MB/s** with our program. The bottleneck is a buffer in the chip that holds one single packet
[measured, 2026-12-21 and 2026-12-22, one unit].

## The test

A custom test image showed the internal storage and the card to a computer as two disks, **read-only**.

First came the safety check. The computer sent a write command directly to the player, past its own protection, with
the bytes that were already there. The player refused it. Only then did we measure.

## Results

| How the player reads and sends | Speed |
|---|---|
| read a piece, send it, read the next | 3.6 MB/s |
| read the next piece while sending | 3.8 MB/s |
| the same, in pieces of 64 KiB | 4.1 MB/s |
| several packets for each transfer | hangs |

Files copied to the computer were identical to the originals.

## Where the time goes

A packet has 512 bytes. The chip's send buffer has room for exactly one. The program fills it, waits until it has left,
and fills it again. At 3.8 MB/s that is about 135 µs for each packet. Reading the card faster hardly helps, as the
second and third rows show.

The cure would be to queue several packets. That attempt hung at the first read, and the computer reset the player over
and over. Two limits of the chip explain it. Its queue has only two places, where we had assumed eight. And its counters
are too small for a transfer of the size we asked for. Both can be read from the chip's own description registers. We had
not looked. The emulator could not warn us, because it had the same wrong assumption built in.

## What it changed

* The limits are on the reference site:
  [USB controller](https://ap30.ensui.dev/hardware/usb#rknanod-usb-otg-controller).
* The emulator now has them too.

## What is still open

* How fast it can get with transfers of a size that fits.
* How fast the official firmware is, measured in the same way.
* How much current the player draws from the computer.

## Lesson

An emulator repeats what its authors believe. It finds mistakes in the program, not in the beliefs.

Records: [first run](https://github.com/ensui-dev/munix/blob/main/tests/results/2026-12-21-m13a-ap30.toml), [second run](https://github.com/ensui-dev/munix/blob/main/tests/results/2026-12-22-m13a-ap30.toml).
