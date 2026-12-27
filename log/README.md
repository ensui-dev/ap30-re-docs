# Research log

The main steps by date. All dates are from the project's own records.

| Date | Step |
|---|---|
| 2026-11-16 | Work starts. The [update image](../firmware/image_format.md) is taken apart. |
| 2026-11-17 | First Ghidra project with the real memory map. [Loader entry by button](../experiments/loader_entry.md) works. Full flash backup. V1.7.8 installed. First changed image, and back again. |
| 2026-11-18 | All 819 resident functions named. [Boot loader](../firmware/boot_loader.md) read out and disassembled. [Hang test](../experiments/hang_test.md): recovery proven. Decoder libraries recognised in the second core. All 5237 functions named; four hidden games found. |
| 2026-11-19 | Annotated assembly rebuilds the official image byte for byte. The [matching rebuild](../matching/README.md) in C starts. |
| 2026-11-22 | The player is opened. The chip marking confirms the RKNanoD-G. |
| 2026-11-24 | [Fallback test](../experiments/fallback_test.md): the second firmware copy starts when the first fails its check. V1.8.3 [compared](../firmware/version_comparison.md) with V1.7.8. |
| 2026-11-25 | Gapless playback checked on the device. First results from own test programs: display, input, memory protection (neither core has it). |
| 2026-11-29 | Key, wheel and power inputs measured. |
| 2026-11-30 | [Board tracing](../hardware/README.md) from photos: parts, positions, first connections. Storage chip shown to use the SD protocol. The 3.5 mm jack detection found. |
| 2026-12-06 | Markings looked up. The microphone is shown to belong to the USB-audio chip. |
| 2026-12-26 | This site starts. |
| 2026-12-27 | The loader's [hardware side](../firmware/boot_loader.md#a-second-look-what-the-loader-does-to-the-hardware) is read: why a start takes long, and when the fallback fails. The last 64 unread sectors turn out to be empty. The chip's [boot ROM](../firmware/boot_loader.md#before-the-loader-the-boot-rom) is read and studied. The [compiler](../matching/compiler.md#is-it-really-this-build) reproduces a library that Arm built with it. |

Test programs after 2026-11-25 belong to [MUNIX](https://munix.ensui.dev), an open firmware for the AP30. Its
[milestones](https://munix.ensui.dev/milestones/) describe each test.
