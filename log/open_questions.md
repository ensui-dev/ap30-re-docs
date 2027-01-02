# Open questions

What is unknown, and what would settle it. If you can answer one, see [Contributing](../CONTRIBUTING.md).

## Boot and recovery

| Question | What would answer it |
|---|---|
| Where does the two-second slow USB phase at every start come from? By their code, neither the boot ROM nor the loader starts USB there. | a USB capture of a start |
| Can the player start from a microSD card when its internal loader is damaged? The boot ROM has the code for it. | a test on a player whose loader is already broken |
| Does a small custom image really lose the fallback to the second copy, as the code says? | the [fallback test](../experiments/fallback_test.md) with an image that states less than 14 MiB |
| Is the sleeping USB transceiver the whole reason why the [software way into the loader](../experiments/loader_entry.md#what-is-still-open) fails with the official firmware? | the same place in the code of V1.8.3, and our own firmware restarting with the transceiver left asleep |
| How does a player in loader mode behave on battery? | the code predicts it stays on, with a black screen, until the 8-second reset |
| Which part makes the 8-second reset? | an oscilloscope on the power-hold and reset lines during a long press |

## Board

| Question | What would answer it |
|---|---|
| Is the 4.4 mm output balanced? | continuity from the jack's contacts to ground: only one may connect |
| How is the 4.4 mm plug detected? | continuity from its switch contact; no input we tested reacts |
| Does the `TX` pad carry the loader's serial output? The loader sends it on the line to the Bluetooth module. | a 3.3 V serial adapter at 115200 baud during a start |
| What are the parts marked `4576`, `L2AOU`, `mBJ3H`, `S2ZQ` and `06T2`? | a marking table, or their voltages |
| What does the chip marked `A80Q` switch? | continuity to the jacks and the microphone |
| How are the keys wired to their one input? | resistance between the switches |

The [measurement list](../hardware/README.md#what-comes-next) explains how to do these safely.

## Firmware

| Question | What would answer it |
|---|---|
| Was the decoder rollback in V1.7.8 the stutter fix? | the same problem files on both versions |
| Which change fixed the custom EQ in V1.7.8? | a closer comparison of the EQ code in 5.0.0 and V1.7.8 |
| Do the possible gapless bugs in V1.8.3 occur in practice? | seek inside a track that started without a gap, and watch the time |
| Why did another project need to format the volume before each install? | an install with a fragmented file |
| Do favourites still vanish after a card swap in V1.8.3? | mark some on the card, take it out, put it back |
| Does the official firmware go silent for some seconds when USB power arrives? | plug in a charger while music plays |

More open points are at the end of each page on [ap30.ensui.dev](https://ap30.ensui.dev).
