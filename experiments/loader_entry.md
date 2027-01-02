# Finding the way into the loader

**Question:** the loader has a USB service mode. How do you get there?

## Two candidates

Reading the firmware suggested two ways [AP30]:

* **By software.** The firmware, connected as a USB disk, restarts into the loader when it receives one special
  command.
* **By button.** The loader reads the key input at start. Only one of the keys gives a value low enough: the one with
  code 0x004. Which physical button that is, the code does not say.

## The software way, first try: half a success

The command was accepted. The screen went black, so the player had restarted into *something*. But the computer saw no
new device, only connection errors.

We tried another port, a hub, a second attempt, and an older connection method in the kernel. The conclusion was that
this laptop could not talk to the loader. **That conclusion was wrong**, but only the next test could show it.

## The button way: success

Holding **D-pad Right and Power** with the cable connected gave this [measured, 2026-11-17]:

1. about two seconds of a slow device that fails to connect;
2. then a fast device, `2207:262d`, which the service tool recognised as a loader.

It was the same laptop and the same port as before. The two seconds of errors come with *every* start on USB power,
also a normal one. We had mistaken this phase for the loader mode itself.

## The software way, solved for our own firmware

[MUNIX](https://munix.ensui.dev), our own firmware, answers the same command and leaves the same marker for the loader. In December 2026 that
failed as well: a black screen and no USB device. We blamed the USB block, which the image had switched off before the restart. Switching it on again
was not enough. Two faults were behind it, both found on 1 January 2027 [measured]:

1. **One bit kept USB dead.** A restart by software doesn't reset the chip's USB settings; they stay as the firmware left them. MUNIX had set
   one register (`GRF_UOC_CON2`) to the reset value in the chip's manual, 0. After a real power-on, its bit 3 is 1. With 0 the
   USB controller takes itself for the computer's side of the cable, and USB stays dead until the power is cut, in the loader too. With the
   values read after a power-on put back, the loader appeared in 3 of 3 tries.
2. **The watchdog cut the loader off.** The watchdog, a timer that restarts a hung player, runs on over such a restart. The loader never
   resets it, so it was cut off after about 1.9 s. With the watchdog stopped just before the restart, the loader stayed for the whole 62 s of the test.

Since then it has worked every time with versions that have both corrections, with the cable connected and the player running. Installing a firmware and
reading test logs now need no button [measured, 2027-01-02, one player].

**What it doesn't change:** this way needs a firmware that still runs. For a player that doesn't start, D-pad Right and Power stay the way in.

## The command in the official firmware

We tried it again three times with V1.8.3, connected as a USB disk [measured, 2027-01-02, one player, one Linux
laptop]. Each time the firmware accepted the command, the screen went black and the disk disappeared, but `2207:262d` never came: not within 60 s in the first try,
nor within about 30 s in the other two. Pulling the cable and plugging it in again didn't help, neither at once nor after a minute. Holding Power for about 8 s started the player normally.

The likely reason was found in the code of V1.7.8 the same day. When the firmware shuts USB down, it puts the chip's USB transceiver to sleep. Before this restart it doesn't wake it
again; it does so only on another path, which leads to the chip's built-in start program [AP30, code]. The setting survives the restart [measured with our own firmware], and the loader doesn't seem to
change it [inference]. So the loader probably runs, but nobody can see it over USB. It's a relative of our own first fault, not the same one.

An earlier version of this page said that the official firmware puts its USB settings back before the restart. That was wrong.

**With the official firmware, the buttons are the way in.**

## What is still open

* The code was read in V1.7.8 and the tries were made with V1.8.3. Whether both do the same here has not been checked.
* That the loader leaves the transceiver asleep is a conclusion, not a measurement.

## Lessons

* Record the **normal** case first. A log of an ordinary start would have shown the two-second phase at once.
* A reset value in a manual is a claim. Read the register after a real power-on before you write it back.
* "It does not work on my computer" needs a second computer before it becomes a finding.
