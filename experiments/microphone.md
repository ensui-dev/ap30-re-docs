# Whose microphone is it?

**Question:** there is a small brass capsule next to the 4.4 mm jack. Is it a microphone, and can the main chip record
from it?

**Answer:** it is a microphone, but it belongs to the **USB-audio chip**. The main chip cannot hear it
[measured, 2026-12-06, one unit].

The main chip has inputs for microphones. The official firmware never uses them. So the only way to know was to try.

## Test 1: no answer at all

A test program switched on these inputs and showed the level. Tapping next to the capsule changed nothing. Case closed?

No. The program had also tried six *settings*: microphone or line input, more or less gain, two supply voltages. **All
six gave the same numbers.** Raising the gain must change something, if only the noise. If it does not, the signal does
not come from the input at all. The test said nothing about the microphone.

## Test 2: a control that moves

The cause was a register that the chip's manual describes wrongly: it prints a copy of the register before it. In
truth it switches the inputs off, and it does so after every reset. The program had left it alone.

With the inputs on:

* 10 dB more gain made the constant part of the signal three times as large, just as it should. **Now the test worked.**
* Taps and voice still changed nothing.

So there is no working microphone on the main chip's inputs. One that needs a supply we do not know how to switch on
was still possible.

## Test 3: ask the other chip

In USB DAC mode a separate chip talks to the computer. The computer lists a recording device named "AP30". We recorded
from it with nothing in the jacks:

| | Level |
|---|---|
| quiet room | -66 to -70 dBFS |
| tapping next to the capsule, or speaking | -15 to -25 dBFS |

Left and right were the same, sample for sample. That is one microphone, and it is this one.

## What it changed

No firmware for the main chip can record from the built-in microphone. A computer can, in USB DAC mode. Details:
[USB](https://ap30.ensui.dev/hardware/usb#the-realtek-alc5686-usb-dac-mode).

## Lesson

"Nothing happened" is a result only if the same test shows that something *can* happen.

Records: [test 1](https://github.com/ensui-dev/munix/blob/main/tests/results/2026-12-06-m7c-ap30.toml), [test 2](https://github.com/ensui-dev/munix/blob/main/tests/results/2026-12-06-m7d-ap30.toml).
