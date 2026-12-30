# Does a write through a null pointer crash the player?

**Question:** when music has been played, the stock firmware writes a zero to address 0 as it switches off. That address belongs to
the chip's boot ROM. Does the player crash there?

**Answer:** no. The chip **ignores** the write: no fault, and the ROM stays the same [measured, 2026-12-29, one unit, three runs].

## Where the question came from

A member of the Hidizs Discord server reported a player that froze and restarted at auto-off, and named this write as the
cause. Reading the code confirmed the write, in V1.7.8 and in V1.8.3. An emulated player did crash there, and it was reset
21.5 seconds later. Everything seemed to fit.

But the emulator crashed only because we had built it that way. The chip's manual doesn't say what a write to the ROM does, so we had assumed a fault.
**An emulator can't answer a question about a fact that somebody had to guess for it.**

## The test

A small program on the player wrote to the first word of the ROM, to one in it and to the last. It used words, half words and
single bytes. After each write it noted whether the processor reported a fault. At the end it checked that the whole ROM was still the same.

A test that finds *nothing* needs controls. One write that must fault did, and one write to ordinary memory arrived. So a fault would have
been seen.

## Results

| Access by core A | What happens |
|---|---|
| write to the ROM, 0x0000 to 0x3FFF | ignored |
| read or write at 0x4000 and 0xFFFC, just behind the ROM | bus fault |
| read or write at 0x02000000, where there is nothing | bus fault |

A write fault usually comes late, because writes wait in a small buffer. It is late by time, not by a number of
instructions: once the processor had gone on for six, but with a slow division behind the write the fault came at the very next one. With the buffer switched off, the fault names the right place.

## What it changed

* The report's cause was ruled out. If that freeze happened on a player, something else caused it. The mistake in the code is still
  a mistake, and the patch proposed with the report is correct and harmless.
* The emulator, [ap30emu](https://ap30emu.ensui.dev), now ignores such writes too.
* For anybody who writes firmware for this chip: a null pointer goes unnoticed. The processor's own debug block can watch for
  it, though. The stock firmware never switches that on; [MUNIX](https://munix.ensui.dev/docs/milestones/t32) does.

## What is still open

* What the second core gets. It has other memory at address 0.
* The addresses between the measured ones, and everything from 0x10000 up to the next known memory.

Results on the reference site: [Stray accesses](https://ap30.ensui.dev/hardware/soc_rknanod#stray-accesses),
[The debug watch](https://ap30.ensui.dev/hardware/soc_rknanod#the-debug-watch-dwt). Records:
[writes to the ROM](https://github.com/ensui-dev/munix/blob/main/tests/results/2026-12-29-t31-ap30.toml),
[behind the ROM, and the debug watch](https://github.com/ensui-dev/munix/blob/main/tests/results/2026-12-29-t32-ap30.toml).
