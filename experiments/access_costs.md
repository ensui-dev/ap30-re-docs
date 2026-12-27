# What a memory access costs

**Question:** the clock can go from 48 to 200 MHz. Does the player then run four times as fast?

**Answer:** no, about **three** times, and much less when a program mostly talks to the other core's memory or to the
chip's peripherals [measured, 2026-11-25 to 2026-12-26, one unit].

## First sign

The first test of the faster clock used the official firmware's settings. The new clock was stable after 82 µs. A fixed
loop then ran 3.0 times as fast, not 4.17 times. At 200 MHz the memory needs one extra cycle for each access.

## The method

A loop repeats one kind of access 4096 times, with interrupts off, timed by a counter that always runs at 24 MHz. The
same loop with empty instructions is subtracted. The best of three runs counts. A second start of the player gave the
same figures within 0.05 cycles. Repeats on other days stayed within 0.1.

## Results

Cycles for each access by the **first core**:

| Access | at 48 MHz | at 200 MHz |
|---|---|---|
| read from its data memory | 1.24 | 2.26 |
| write to its data memory | 1.11 | 1.26 |
| read from its program memory | 1.87 | 3.48 |
| read from the second core's memory, first / second block | 8.37 / 9.37 | 12.51 / 14.51 |
| read from a peripheral register | 4.12 | 15.51 |
| write to a peripheral register | 3.62 | 15.50 |
| interrupt, in and out | 21 | 26 |

The peripheral rows are the surprise. In time, both columns are about 80 nanoseconds: a faster core only waits for more
cycles.

The **second core** at three clocks (the first core ran at 48 MHz in the first column and at 200 MHz in the others):

| Access | 48 MHz | 100 MHz | 200 MHz |
|---|---|---|---|
| read from its own memory | 1.25 | 1.25 | 2.25 |
| read from the first core's memory | 9.41 | 7.26 | 10.40 |
| write to the first core's memory | 8.65 | 5.76 | 8.66 |

So the second core does run at 200 MHz, together with the first. But reading its own memory then takes 11 nanoseconds
instead of 12.5. Work that is mostly memory gains little from the second 100 MHz.

## What it changed

* Data belongs in the memory of the core that uses it. Crossing over costs five to eleven times as much.
* Polling a peripheral in a tight loop is waste at any clock.
* An emulator can now be checked against real figures. Several of its guesses were wrong.

## What is still open

* How the memory cost changes while both cores and the transfer hardware are busy at once.
* The highest stable clock. We tried nothing above 200 MHz.

The full table is on the reference site:
[Memory as seen by each core](https://ap30.ensui.dev/hardware/dual_core#memory-as-seen-by-each-core). Records:
[clock change](https://github.com/ensui-dev/munix/blob/main/tests/results/2026-11-25-m4d-ap30.toml), [first run](https://github.com/ensui-dev/munix/blob/main/tests/results/2026-12-21-t10-ap30.toml),
[second core at 200 MHz](https://github.com/ensui-dev/munix/blob/main/tests/results/2026-12-22-t10-ap30.toml), [repeat](https://github.com/ensui-dev/munix/blob/main/tests/results/2026-12-26-t10-ap30.toml).
