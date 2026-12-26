# Cross-checking

Two independent analyses that agree are worth more than one that is sure of itself. Three kinds of comparison were
used.

## With another AP30 project

[nkahoang/hidizs-ap30-game-emu](https://github.com/nkahoang/hidizs-ap30-game-emu) puts a Game Boy emulator into a game
slot of the same firmware, V1.7.8. Its findings were read point by point against ours on 2026-11-18.

* **Agreement** on the container, the section table, the picture format, the screen size, the key events and the
  decoder modules.
* **They added** the reading of each key in detail, the game module interface, and memory that is free while a game
  runs.
* **We could answer** some of their open points. The biggest: they knew no way to recover a player that does not boot.
  [The hang test](../experiments/hang_test.md) found one.
* **Still open:** their early installs failed unless the volume was formatted first. Ours never needed that. A read
  failure on that volume is the likely cause [?].

## With the Echo Mini

The Snowsky Echo Mini uses the same chip and shares code with the AP30. Several projects study it, among them
[echo-mini-newfw](https://github.com/berettavexee/echo-mini-newfw) with its long ETUDE study. Three rules keep that
useful and honest:

1. An Echo Mini fact is a **hypothesis** for the AP30, tagged [EM], until the AP30's own code or a measurement
   confirms it.
2. Addresses never carry over. Module numbers are shifted by two: the Echo Mini's module 73 is the AP30's 71.
3. Differences are results as well. The Echo Mini has other DAC chips and an older loader.

A good example is the message protocol between the two cores. The study describes it from outside, by running the
original decoder modules under its own main program. Our reading of the AP30's code from inside gave the same command
numbers.

## With other firmware versions

Comparing releases of the same firmware shows what a change really touched:
[Version comparison](../firmware/version_comparison.md).

## What a cross-check cannot do

Agreement between projects that share a source proves nothing. If two notes both cite the same study, that is one
source, and it is counted as one.
