# Version comparison

**Question:** what did a release really change? Change notes are short, and "fixed playback stutter" can mean many
things.

The results per release are on
[Firmware releases](https://ap30.ensui.dev/overview/firmware_releases). This page is about the method.

## Compare in layers

1. **Container.** Dates, sizes and which blocks changed at all. V1.8.3 has the same texts, fonts and 478 pictures as
   V1.7.8, so it adds no menu item.
2. **Sections.** Second-core modules sit at a fixed address, so equal bytes mean equal code. In V1.8.3 nine of the ten
   decoders are untouched. Only FLAC is new.
3. **Functions.** Everywhere else, new code moves the old. Addresses and branches are masked before comparing.

For V1.7.8 to V1.8.3 the function layer gave [AP30]:

| Result | Functions |
|---|---|
| byte-identical | 3734 |
| the same code at new addresses | 1360 |
| changed | 172 |
| gone | 29 |

About 33 KiB of code is new. Instead of 5300 functions, there were 172 to read, plus the new ones.

## Then test the claim on the player

The code said that gapless playback works only from FLAC to FLAC with the same sample rate, bit depth and channel count.
A set of test files with one difference each checked that on a player with V1.8.3 [measured, 2026-11-25]:

| Transition | Gap? |
|---|---|
| FLAC 16/44.1 → same; FLAC 24/96 → same | none |
| 44.1 → 48 kHz · 16 → 24 bit · stereo → mono | yes |
| MP3 → MP3, WAV → WAV | yes |

One difference per test is the point. A mixed playlist would have shown "sometimes there is a gap".

## A surprise

V1.7.8's decoders for MP3, WMA, AAC, OGG, FLAC, DSDIFF and DSF are byte-identical to *older* Echo Mini modules, while
the factory firmware two months earlier used newer ones for most of them. Going back may be part of the stutter fix [?].
Without the byte comparison, nobody would have looked for a step backwards.
