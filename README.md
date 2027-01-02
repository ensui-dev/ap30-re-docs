# Reverse engineering the Hidizs AP30

The Hidizs AP30 "Music Boy" is a small music player with buttons, a volume wheel and 29 built-in games. Its firmware
is closed and Hidizs publishes no technical documentation. This site shows **how it was taken apart**: the methods,
the experiments, the evidence behind each result, the wrong turns, and what is still unknown.

It has a sister site. **[ap30.ensui.dev](https://ap30.ensui.dev) holds the results** (how the player works, file
formats, recovery guide, known bugs). This site holds the **work behind them**. If you own an AP30 and want to use,
repair or modify it, start there. If you want to know why we believe something, or want to do the same with another
device, start here.

> Unofficial, and not affiliated with Hidizs or Rockchip. No vendor code, firmware images or flash dumps are
> published here.

## Where to start

| You want to… | Read |
|---|---|
| see the whole approach in ten minutes | [Method](method/README.md) |
| set up Ghidra for a firmware like this one | [Ghidra workflow](method/ghidra_workflow.md) |
| see how 5237 functions got names in two days | [Naming every function](method/naming_functions.md) |
| know how the "cannot be recovered" claim was tested | [The hang test](experiments/hang_test.md) |
| read what was measured on a real player | [Device experiments](experiments/README.md) |
| look at the board, its parts and connections | [Board tracing](hardware/README.md) |
| learn how a firmware is rebuilt from C, byte for byte | [Matching rebuild](matching/README.md) |
| avoid our mistakes | [What we got wrong](method/mistakes.md) |
| help | [Open questions](log/open_questions.md) and [Contributing](CONTRIBUTING.md) |

## State of the research

| Area | State |
|---|---|
| Update image format | complete; an image can be unpacked and rebuilt byte for byte |
| Function naming (V1.7.8) | 5367 of 5367 functions named |
| Boot loader | read from the player and disassembled |
| Recovery from an image that does not boot | proven on the device, 2026-11-18 |
| Board | 102 parts listed, 49 of them identified; 31 connections confirmed, 42 inferred |
| Matching rebuild | 5738 of 5902 compared functions give the original bytes |

## Layout

```
README.md                    this page
method/
  README.md                  the approach, start to finish
  evidence.md                tags, evidence levels, what is never published
  tools.md                   programs used, and the ones written for this
  ghidra_workflow.md         memory map, overlays, a reproducible project
  naming_functions.md        five phases, library matching, copying names between modules
  cross_checking.md          comparing with other projects and firmware versions
  mistakes.md                what we got wrong, and how it came out
firmware/
  README.md                  index of the firmware studies
  image_format.md            from an unknown file to a byte-identical repack
  boot_loader.md             reading the loader out of the player
  second_core.md             the second processor and its decoders
  library_rebuild.md         from "it shows a screen after a crash" to the code that does it
  version_comparison.md      what changed between releases
  gapless.md                 how V1.8.3 joins two tracks, and the test by ear
  decoders.md                which decoder is which, who wrote it, and the step back in V1.7.8
  games.md                   finding 29 games, and four that no menu starts
  settings_and_favourites.md the settings record, and why favourites vanish
experiments/
  README.md                  index, rules for tests on the device
  loader_entry.md            finding the way into the loader
  hang_test.md               can a player that does not boot be recovered?
  fallback_test.md           when the second firmware copy is used
  processor_features.md      core revision and memory protection, read by blinking
  second_core_start.md       five tries to start the second core
  access_costs.md            48 against 200 MHz, and what a memory access costs
  keys_and_wheel.md          raw signals of the keys and the wheel
  storage_chip.md            SD or eMMC, and how fast
  audio_lines.md             control lines of DAC and amplifier, jack detection
  sample_rates.md            six rates against the crystal
  microphone.md              which chip the capsule belongs to
  usb_power_arrives.md       Power key, cable, and 4.5 seconds of silence
  usb_transfer.md            why copying is slow
  null_writes.md             what a write through a null pointer does
  display_scan.md            scan direction, refresh rate, tearing
hardware/
  README.md                  how the board was traced without desoldering
  parts.md                   every part: marking, status, evidence
  nets.md                    every known or inferred connection
  kicad.md                   the KiCad project and its limits
matching/
  README.md                  what a matching rebuild is, and why
  compiler.md                finding the exact compiler and options
  technique.md               from "almost" to identical
  progress.md                figures and what they mean
log/
  README.md                  the research log by date
  open_questions.md          what is unknown, and what would answer it
```

## Rules for this collection

1. **Every claim carries its evidence.** The tags are explained in [Evidence and tags](method/evidence.md).
2. **Own words only.** No decompiled or disassembled vendor code, no SDK source, no vendor images or text dumps.
3. **No personal data** and no device serials.
4. **Mistakes stay visible.** A corrected claim says what was wrong before.
5. **Results live once.** If a fact is documented on [ap30.ensui.dev](https://ap30.ensui.dev), this site links to it.

## Related projects

[AP30 docs](https://ap30.ensui.dev) (reference) · [MUNIX](https://munix.ensui.dev) (an open kernel for the AP30's chip) ·
[namix](https://namix.ensui.dev) (a music player made with it, no version to install yet) ·
[AP30EMU](https://ap30emu.ensui.dev) (an emulator) ·
[community projects](https://ap30.ensui.dev/related/community_projects), Aerogel included.

## Licence

Text and drawings [CC BY 4.0](LICENSES/CC-BY-4.0.txt), tables and snippets [CC0 1.0](LICENSES/CC0-1.0.txt). Details:
[LICENSE](LICENSE).
