# Are the sample rates right?

**Question:** the player makes all its audio clocks from one 24 MHz crystal. Does a 44.1 kHz file really play at
44.1 kHz?

**Answer:** yes, and so do 48, 88.2, 96 and 192 kHz. But **176.4 kHz runs 0.68 % too fast**
[measured, 2026-11-30, one unit].

## The method

No instrument was needed. The transfer hardware tells how many samples it has fetched. A timer on the crystal tells
the time. Compare both over two seconds, and you have the rate.

This compares the player with its *own* crystal. An error of the crystal itself would stay hidden. But a wrong divider
shows at once.

## Results

| Wanted | Measured | Difference |
|---|---|---|
| 44,100 Hz | 44,100.5 | +12 ppm |
| 48,000 Hz | 48,000.4 | +8 ppm |
| 88,200 Hz | 88,198.7 | -13 ppm |
| 96,000 Hz | 96,000.7 | +8 ppm |
| 176,400 Hz | **177,606.1** | **+6837 ppm** |
| 192,000 Hz | 192,001.3 | +7 ppm |

The settings were those of the official firmware. The small differences are noise of the method, about 15 ppm either
way. The one at 176.4 kHz is real. It makes the music about 12 cents sharp, an eighth of a semitone. The official
firmware uses the same setting, so it very likely plays such files sharp as well [inference].

A change of rate took 137 to 146 ms with our program.

## The day the clock seemed to drift

A week later, a ten-minute run at 48 kHz gave readings between -79 and +120 ppm. The same clock had been steady before.
Was something wrong with the player?

Probably not. The transfer hardware fetches samples in groups of eight. If a reading falls just before or just after a
group, it is off by eight samples, which is 83 ppm of two seconds. In the first test the timing happened to be regular,
and that hid the effect [inference]. The run itself was clean: no gap in ten minutes [measured, 2026-12-06].

## What it changed

* The [reference table](https://ap30.ensui.dev/hardware/audio_dac_cs43198) marks 176.4 kHz as wrong.
* A firmware of our own needs another setting for this rate.

## What is still open

* 8 to 32, 64 and 128 kHz. Some of these look suspicious on paper.
* The official firmware itself, measured from outside.

## Lesson

Before you blame the clock, ask how fine your ruler is.

Records: [rates](https://github.com/ensui-dev/munix/blob/main/tests/results/2026-11-30-m7b-ap30.toml), [ten minutes](https://github.com/ensui-dev/munix/blob/main/tests/results/2026-12-06-m7c-ap30.toml).
