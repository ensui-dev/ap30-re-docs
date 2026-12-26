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
area except those 64.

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
| What keeps the player switched on? | the loader sets the power-hold pin; the firmware only ever clears it |

The last one explained a riddle. In the firmware, no code could be found that keeps the power on.

## What is left

* The loader's start message says version 4.15, but the firmware reads 4.16 from the same area.
* On *every* start with USB power, the computer sees a slow device for about two seconds that fails to connect. The
  cause is not found.
