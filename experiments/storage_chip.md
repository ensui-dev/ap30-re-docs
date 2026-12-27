# What kind of chip is the storage?

**Question:** the internal storage was called "eMMC" in all our notes, because it sits on the chip's eMMC connection. Is
it one?

**Answer:** no. It behaves like a small **SD card**: SD 2.0, 480 MiB [measured, 2026-11-30, one unit].

## Making a test that cannot do harm

The loader lives on this chip. A wrong write could leave a player that never starts. So the test program had **no
write command at all**. Every command had to pass one list of allowed ones, and the build failed if any other code
touched the storage hardware. Refused commands were counted. The count stayed at 0.

## The answer

SD cards and eMMC chips start differently. An SD card answers a certain question at the start; an eMMC chip stays
silent. This chip answered.

| Item | Result |
|---|---|
| Standard | SD 2.0, standard capacity |
| Size | 983,040 sectors, 480 MiB |
| Addresses | in **bytes** |
| Connection | 4 lines, High Speed accepted |

The third row corrected our notes, which had assumed addresses in sectors. With that mistake, a program would read, or
write, in the wrong place.

As a check, the program read the whole second firmware copy, 28 MiB. Its checksum was that of the official file.

## How fast?

| Reading | Internal | microSD |
|---|---|---|
| each word moved by the processor, 48 MHz | 10.6 MB/s | 8.5 MB/s |
| moved by the transfer hardware (DMA) | 19.8 MB/s | 18.9 MB/s |

The first row did not change when the storage clock was halved. So the *processor* was the limit, not the chip.

A later test looked at the size of each read [measured, 2026-12-21, KiB/s, best of three]:

| Read size | Internal | microSD, a 512 GB card |
|---|---|---|
| 4 KiB | 8000 | 4007 |
| 16 KiB | 16,000 | 11,160 |
| 64 KiB | 18,287 | 17,289 |
| 128 KiB | 19,350 | 19,717 |

Each command costs about half a millisecond on the internal chip and one on this card, whatever its size. Small reads
are mostly waiting. Letting the processor sleep meanwhile costs only 1 to 2 %.

## What it changed

* All pages now say SD NAND, not eMMC.
* Read music in pieces of 64 KiB: on this card that is 55 % faster than 16 KiB.

## What is still open

* Speed on other cards. One card says little about the rest.
* The maker's data sheet for the chip.

Results on the reference site: [Storage](https://ap30.ensui.dev/hardware/storage). Records:
[identification](https://github.com/ensui-dev/munix/blob/main/tests/results/2026-11-30-m6a-ap30.toml), [DMA](https://github.com/ensui-dev/munix/blob/main/tests/results/2026-11-30-m6b-ap30.toml),
[read sizes](https://github.com/ensui-dev/munix/blob/main/tests/results/2026-12-21-t11-ap30.toml).
