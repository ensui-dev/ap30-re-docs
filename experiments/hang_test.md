# The hang test

**Question:** can a player whose firmware hangs at start be recovered, with its case closed?

**Answer: yes** [measured, 2026-11-18, V1.7.8, loader 4.16]. At the time, other projects warned that an AP30 that does
not boot could not be saved.

## What had to be true

Recovery needs three things, and each was tested on its own first.

| Needed | Doubt | Test |
|---|---|---|
| a restart while the firmware hangs | the reset might be done by the firmware itself | hold Power with no firmware running, and with the firmware stuck in a known loop |
| the way into the loader | the loader might need help from the firmware | read the loader's code: the button check runs before any firmware |
| a reliable write of the whole firmware | only single sectors had been written | rewrite both copies with their own bytes, 28 MiB each |

## The reset is made by hardware

With the loader running and a black screen, holding Power restarted the player after about 8 seconds. With the firmware
at the end of its own power-off, in a loop that can only restart once the key is *released*, it restarted too, with the
key still held. And while Power stayed held, it kept restarting every 10.5 seconds.

No program can be responsible for all three. The reset comes from the hardware, and a hung firmware cannot block it.

## The test

1. Build a patch of one sector: the first instruction of the firmware's main function becomes a jump to itself.
   Two bytes change. The header stays valid, so the loader accepts the image.
2. Write that sector and read it back.
3. Restart, twice. The first restart led back into the loader, because entering by button leaves a marker for one more
   loader start. After the second, the player disconnected, and then **nothing for 160 seconds**: black screen, no USB, no restart, and no use
   of the second copy.
4. Hold D-pad Right and Power. The first try failed: both keys were released together, and the player hung again. On the
   second try D-pad Right stayed down until `2207:262d` appeared. **The loader was back.**
5. Write the complete original firmware and read it back: the hash is the original one.
6. Restart. Normal start, music plays.

## What it does not show

* The loader itself was intact. If its area is destroyed, this way is gone.
* The storage chip answered. The loader sets it up before it reads the button [AP30].
* USB was connected the whole time. The same on battery is untested.
* One player, one loader version.

## Why it was worth breaking a working player

"It should be recoverable" is a guess until it has been done. After this test, every later experiment had a known worst
case: a few minutes with a cable. The step-by-step guide is
[Recovery](https://ap30.ensui.dev/guides/recovery).
