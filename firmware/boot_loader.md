# The boot loader

**Question:** what runs before the firmware, and what does it decide?

**Why it matters:** a broken firmware can only be replaced if something else still works. Update images contain no
loader, so its code had to come from the player.

The result is on [Boot loader](https://ap30.ensui.dev/firmware/boot_loader). This is how it was read.

## Finding a way to read it

The loader has a USB mode for service tools. Its normal read command starts at the first firmware sector, so sector 0
of the tool is sector 0x2000 of the chip. Everything before that is invisible.

A second, older command reads single sectors in another way. The first try returned what looked like noise [measured,
2026-11-18]:

* The answer was 16 bytes longer than expected, which had put the client out of step. The loader sends 528 bytes per
  sector.
* The noise was not random. Rockchip's tools scramble this area with a fixed, publicly known key. Unscrambled, the
  first sector started with the known mark of a Rockchip loader area.

## Where does this view start?

The command's sector 0 was not the chip's sector 0. The proof came from the far end: its sectors 0x1FC0 to 0x1FFF were
identical to the first 64 sectors of the firmware. So this view is shifted by 64 sectors, and it covers the whole hidden
area except those 64. A test program read them later: they hold no data, only empty sectors [measured, 2026-12-27].

Three full reads gave the same hash. A fourth, six days later, did too: normal use does not change this area.

## What the code said

The area holds five identical copies of the loader. The main part is only 18 KiB, small enough to read in full. It
answered questions that tests from outside had left open:

| Open question | Answer in the code [AP30] |
|---|---|
| Which button leads to USB mode? | D-pad Right, sampled up to 500 times, and only with USB power present |
| What does it check before it starts the firmware? | the tag, and that both headers agree; nothing else |
| When does it use the second copy? | only if the first one fails that check, never after a crash |
| Why does the reset command sometimes lead back to the loader? | entering by button leaves a marker for *one* more loader start |
| What keeps the player switched on? | the loader, which sets the power-hold pin at its very start |

The last answer was half right. We first wrote that the firmware never sets this pin itself. It does, once more, in its
[pin set-up](../method/mistakes.md#wrong-conclusions).

## A second look: what the loader does to the hardware

In December the same code was read again, this time for the hardware it touches [AP30, code, 2026-12-27].

* **Why a start takes so long.** The loader reads the firmware one sector at a time, and writes a line of text to a
  serial port after each. At 115200 baud the line takes far longer than the read: about 3.6 ms a sector, some 400
  sectors for V1.7.8, so roughly 1.4 s. USB logs of restarts with a custom image fit that figure [measured].
* **Where the text goes.** To the line that later carries data to the Bluetooth module.
* **Small firmware loses its spare.** The search for the second copy starts behind the first one's stated size and looks
  at 16 places, 1 MiB apart. If the first copy says it is smaller than about 14 MiB, the search ends too early, and
  there is no [fallback](../experiments/fallback_test.md). Read in the code, not tried on the player.
* **The buttons come second.** The loader sets up the storage chip before it reads the button, and waits for the chip
  without a time limit. A chip that stops answering could therefore block the way in by button.

It also settled two older puzzles:

* **Two version numbers.** The start message says 4.15, the loader area says 4.16. The first is built into the program.
  The second very likely comes from Rockchip's packing tool, which has its own number [inference].
* **The slow USB device** that fails to connect at every start with USB power is *not* the loader: its normal path never
  touches USB. What it is instead stays open.

## Before the loader: the boot ROM

The chip starts from 16 KiB of built-in code that nobody can change. A test program that only reads copied it out on the
player, twice, with identical results [AP30, 2026-12-27]. Reading that code answered what we could only guess before:

* **A fixed order.** It looks for a loader on SPI flash (the AP30 has none), then the internal storage, then the microSD
  card, and only then waits for a computer over USB. No button changes this.
* **Few checks.** It compares one word at the start and a short tag at the end of each part. It ignores the checksums
  stored next to them. If one of the five copies is wrong, it takes the next. A read error stops
  this search, and it goes on to the card.
* **The card is a last resort.** It counts only when the internal copy fails. That might rescue a player with a damaged
  loader, but nobody has tried it.
* **No slow USB device here either.** The ROM starts USB only after everything else has failed.

## What is left

* The boot ROM's own USB mode, and a start from the microSD card: read in the code, not tried on the player.
