# What happens when you plug in the cable

**Question:** where is the Power key connected, what does the chip notice when USB power arrives, and why does the
music go silent?

**Answer:** Power is the press of the wheel. The chip sees the cable within a millisecond. The silence lasts about
4.5 seconds, and its cause is **not found yet** [measured, 2026-11-29 and 2026-12-27, one unit].

## The Power key

A program logged one input while we pressed everything on the case. Only pressing the wheel changed it: three short
presses of 301, 400 and 343 ms, and one hold of 3.57 seconds.

## The cable

* The chip's USB status changes in steps, all within about 1 ms.
* The "battery full" line from the charger changes in the same millisecond. It reads 0 with the cable in and 1 without
  it. So it means "full" only while the cable is in.

## The silence

With a custom test image playing a tone, the headphones went silent each time power arrived. The sound came back by
itself. A charger does it too, so it has nothing to do with data.

Two control lines were under suspicion, because the official firmware sets them differently. Each combination was
tried, and the time was taken by ear, with a key press when the tone was back:

| Setting | Silence |
|---|---|
| both lines as they were | 4592 ms |
| first line changed | 4567 ms |
| second line changed | 4528 ms |
| both changed | 4574 ms |

No difference. Meanwhile, the digital side never stopped: no gap in the samples, no error from the DAC.

So the sound is lost *behind* the DAC. The suspect is the separate USB-audio chip, which gets its power from the cable
and starts up at that moment [?].

## A key press that nobody made

In the same test, the Power input went high by itself: from 4 to 201 ms after the cable on one try, from 178 to 375 ms
on another, and not at all on a third. Two tries in November had not shown it.

The official firmware ignores Power for 5 seconds after USB power arrives [AP30, code]. This may be why [?].

## What it changed

* A firmware of our own must ignore Power for a while after the cable goes in, or it may switch itself off.
* Both lines are cleared of suspicion.

## What is still open

* The cause of the silence. An oscilloscope on the output switch would show where the signal stops.
* Whether the official firmware goes silent as well. We have not tried it.

Results on the reference site: [Charging and USB](https://ap30.ensui.dev/hardware/usb#charging-and-usb),
[Power key](https://ap30.ensui.dev/hardware/input#power-key-playon). Records:
[key and cable](https://github.com/ensui-dev/munix/blob/main/tests/results/2026-11-29-m5-ap30.toml), [silence](https://github.com/ensui-dev/munix/blob/main/tests/results/2026-12-27-t24-ap30.toml).
