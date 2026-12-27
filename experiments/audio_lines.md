# What the audio lines do

**Question:** the firmware switches five control lines around the DAC and the amplifier. Which does what? And how does
the player know that headphones are plugged in?

**Answer:** four of the five are identified, and so is the detection of the 3.5 mm jack
[measured, 2026-11-29 and 2026-11-30, one unit]. The 4.4 mm jack keeps its secret.

## First, in silence

The first test made no sound. It only tried to talk to the DAC.

* Before the lines were set, the DAC did not answer. It had no power yet, or was held in reset.
* After them it answered with its id: a CS43198, revision A1.

The first attempt failed at this point, and it was our fault. The unanswered call had left the bus block of the *chip*
in a bad state. After a reset of that block, it worked.

Then each line was set low for 150 ms. To see whether the DAC had lost power, a **marker** was first written into one
of its registers. Only one line, GPIO2_2, made the DAC fall silent, and afterwards the marker was gone.

## Then, by ear

With a quiet tone playing, each line was flipped for two seconds:

| Line | Flipped to | Heard | Role |
|---|---|---|---|
| GPIO2_2 | low | not tried with sound | supply or reset of the DAC |
| GPIO1_4 | low | silence | amplifier on |
| GPIO2_1 | high | silence | mute |
| GPIO0_12 | high | silence | source: takes this DAC off the output |
| GPIO2_14 | high | no change | unknown |

## The jacks

Plugs went in and out while the program logged every input that changed.

* **3.5 mm:** GPIO0_13 goes to 1 when a plug is in.
* **4.4 mm:** nothing changes. Not the line the firmware reads for it, not any other input in three groups of pins, not
  six analogue inputs. Pull-ups as in the official firmware made no difference.
* **The DAC's own plug detection** sees neither jack.

A bare plug could fool such a test, since some circuits sense the headphones and not the plug. So we repeated the
decisive part with headphones attached. The result was the same.

Both jacks play the same signal at the same time.

## What it changed

A program can now switch the sound on and off in the right order. It can pause when the 3.5 mm plug is pulled, but not
for the 4.4 mm plug, because it does not notice.

## What is still open

* How, or whether, the 4.4 mm plug is detected. Continuity on the open board would tell.
* What GPIO2_14 does.
* Whether GPIO2_2 switches the DAC's supply or its reset. Both look the same from here.

Results on the reference site: [Amplifier and jacks](https://ap30.ensui.dev/hardware/audio_amp_rt6863),
[DAC](https://ap30.ensui.dev/hardware/audio_dac_cs43198). Records: [plugs](https://github.com/ensui-dev/munix/blob/main/tests/results/2026-11-29-m5-ap30.toml),
[silent test](https://github.com/ensui-dev/munix/blob/main/tests/results/2026-11-30-m7a-ap30.toml), [by ear](https://github.com/ensui-dev/munix/blob/main/tests/results/2026-11-30-m7b-ap30.toml).
