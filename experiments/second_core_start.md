# Starting the second core

**Question:** can our own program start the second core, and how fast do the two talk?

**Answer:** yes, in about 36 microseconds, once its memory has power **and** its bus clock is running
[measured, 2026-11-25, one unit]. It took five tries in one day to learn the second half of that sentence.

## Five tries

| Try | What was seen | What it meant |
|---|---|---|
| 1 | the light stays on for 81 seconds; even the watchdog does not reset | the mailbox was touched while its power area was off. The access never ends |
| 2 | power first, then progress flashes: three marks, then a reset, again and again | the first write to the second core's memory hangs |
| 3 | the same, but each step is noted in memory that survives a reset | it hangs at the first bank. The clock divider is not the cause |
| 4 | the bus clock of the second core stays on, as in the official firmware | everything passes, but the player resets after each report |
| 5 | the idle sleep is shortened | everything passes, no reset |

The reset in try 4 was our own fault. With nothing to do, the program slept for three seconds. The watchdog waits 1.4.

## Results at 48 MHz

| Measurement | Value |
|---|---|
| power area off / on again | 1.4 µs / 5.0 µs |
| start until the second core reports ready | 36.2 µs |
| message there and back, 1000 times | 42.2 µs at best, 42.9 µs on average |
| restart after a crash made on purpose | 295 µs |
| its memory with the clocks stopped for 1 ms | kept |
| its memory with the power off for 10 ms | lost, all of it |

A later test split the start into parts [measured, 2026-12-22]. The first instruction runs 1.3 µs after the release, and
under 1 µs at higher clocks. So the chip itself adds no real delay. The rest is the program's own preparation.

## Can it also carry sound?

The second core will decode music while the first core's hardware fetches finished samples from the *same* memory. Is
there room for both? A test played 192 kHz from there while the second core loaded that memory with 35 MB/s. It ran for
13:47 minutes without a gap. The transmit buffer never fell below 16 of its 32 places [measured, 2026-12-22].

One thing did cause a gap: starting our set of short memory copies during playback. The likely reason was that all
transfer channels had the same priority. With the chip's original priorities, a repeat had none [measured, 2026-12-26].

## What it changed

The official firmware happens to do everything in an order that avoids all of these traps. You notice them only when you
write your own. They are now listed on the reference site:
[Power, clocks and the mailbox](https://ap30.ensui.dev/hardware/dual_core#power-clocks-and-the-mailbox-device-facts).

## What is still open

* Which of the two mailbox writes raises the signal.
* Which interrupt lines reach the second core. Lines 6, 11, 12, 19 and 20 do. The others were not tried.

## Lessons

* A hang needs a trace that survives the reset. Without one, every failure looks the same.
* Copy the official order first. Simplify later.

Records: [start](https://github.com/ensui-dev/munix/blob/main/tests/results/2026-11-25-m3-ap30.toml), [parts of the start](https://github.com/ensui-dev/munix/blob/main/tests/results/2026-12-22-t10-ap30.toml),
[sound under load](https://github.com/ensui-dev/munix/blob/main/tests/results/2026-12-22-m3b-ap30.toml), [repeat](https://github.com/ensui-dev/munix/blob/main/tests/results/2026-12-26-m3b-ap30.toml).
