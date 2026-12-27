# What the processor can do, read by blinking

**Question:** which revision of the Cortex-M3 is this, and does it have a memory protection unit? An operating system
would like to use one to keep programs apart. The manuals do not say.

**Answer:** both cores are revision r2p0, and **neither has memory protection** [measured, 2026-11-25, one unit].

## How to read a result without a screen

This was the first program of our own on the player. No screen code existed yet, and there is no easy serial port. The
one thing that surely worked was the backlight.

So the program spelled its results in light. Each value starts with a flash of two seconds. Then each hexadecimal digit
is a group of short flashes, one more than its value, so that zero is visible too. A phone filmed it: 7843 frames. A
script turned the brightness back into numbers. The program sent everything twice, and both rounds were identical.

## Results

| Item | Value | Meaning |
|---|---|---|
| Processor id | 0x412FC230 | Cortex-M3, r2p0 |
| Protection regions | 0 | no memory protection unit |
| Interrupt priority, written and read back | 0xF8 | 5 bits, so 32 levels |
| Clock as the loader leaves it | 48 MHz | |

A second program asked the second core the same day. It gave the same id, and no protection either.

## A related question: locks between the cores

The Cortex-M3 has instructions for safe locks. They work only if the memory notices that the *other* core has written in
between. A test stored from the second core at exactly that moment. The first core's store **still succeeded**, in all
four memory areas tried. A control without the second core behaved normally.

So these instructions do **not** protect data shared by the two cores [measured, 2026-11-25].

## What it changed

* Any firmware for this chip must keep its parts apart by care and checks. The hardware will not do it.
* Data shared by the cores needs another scheme: one writer for each value, or one of the chip's mailboxes.

## What is still open

* How many interrupt lines really exist. The register gives only an upper limit.

Results on the reference site: [The MPU question](https://ap30.ensui.dev/hardware/soc_rknanod#the-mpu-question),
[Shared memory](https://ap30.ensui.dev/hardware/dual_core#shared-memory-and-ordering). Records:
[first program](https://github.com/ensui-dev/munix/blob/main/tests/results/2026-11-25-t0-ap30.toml), [second core](https://github.com/ensui-dev/munix/blob/main/tests/results/2026-11-25-m3-ap30.toml).
