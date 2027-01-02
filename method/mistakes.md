# What we got wrong

Every confirmed mistake is logged with its cause. These are the ones with a lesson in them.

## Wrong conclusions

| We said | In fact | How it came out |
|---|---|---|
| "The laptop's USB port cannot talk to the loader." | We had only ever seen the short full-speed phase that *every* boot shows. The real loader mode connects without trouble. | The button combination gave a clean connection on the same port; a second laptop showed the same short phase. |
| "Our image can't reach the loader because it switched USB off." | One register held the manual's reset value instead of the chip's own, and that kept USB dead. | USB was switched on again before the restart, and it still failed. Then the registers were read after a power-on and compared. |
| "The long-press reset takes about 10 seconds." | About 8. The first figure came from starting and stopping a stopwatch by hand. | Repeated with a countdown timer. |
| "The internal storage is a Samsung eMMC." | It is an SD NAND, by its marking from Titan Micro. The name came from the loader's answer. | The opened board showed the chip; the driver code speaks the SD protocol. |
| "The microphone may belong to the main chip." | It belongs to the USB-audio chip. | Recording in USB DAC mode followed taps on the capsule; the main chip's inputs stayed silent. |
| "The firmware never sets the pin that keeps the power on." | The loader sets it first, and the firmware's pin set-up sets it again. | The set-up code was read again for a hardware table. |
| "The headphone amplifier sits under the jack." | It lies fully exposed. The photo was taken at an angle. | Straight photos, corrected for perspective. |
| "The firmware has a bug that corrupts the stack for 11025 Hz files." | There is none. We misread how an instruction inside a conditional block sets the flags. | Compiling the same source with the original compiler gave the same bytes. |

## Wrong names

* **A radio that was a codec.** One group of functions looked like an FM tuner driver. It controls an audio codec chip
  that the AP30 does not have.
* **Swapped pairs.** Free and total disk space, two 16- and 32-bit load helpers, and "disable" and "enable" for an
  interrupt mask were named the wrong way round. A pair needs a second look for exactly this reason.
* **One flag, two ideas.** "Key lock enabled" turned out to be "backlight is on". The code used it to decide whether
  keys are locked, so the name described the use and not the thing.
* **One function, two names.** Where Ghidra split a function, both halves got a name, each convincing.

## Tool traps

* **A size that is not the size.** Ghidra's function length often leaves out the constants stored after the code.
  Using it as a target rejected correct results.
* **The stale object.** An incremental build compared an old file and reported success. Builds are now always complete.
* **The experiment that never ran.** A script changed directory before copying a relative path. Thirteen builds
  compiled the unchanged source and politely reported "no change".
* **An exact match by luck.** A comparison of an empty data block always passes. An empty part now needs a written
  reason.

## What changed because of this

1. A result needs a **control**: a case that must fail, next to the one that should pass.
2. "No change" is suspicious until the build log shows that something was built.
3. A measurement made by hand is repeated with an instrument, or marked as rough.
4. A photo proves a marking. For a connection, it is a hint.
