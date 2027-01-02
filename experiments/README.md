# Device experiments

Tests on a real player, in two groups: first whether it can always be brought back, then what the hardware really does.

## Can the player be saved?

These tests answer one practical question: **if our own firmware does not start, can the player be saved?** Until the
answer was yes, no code of our own went onto it.

> **Do not repeat these to "check" them.** They write to the player's flash. If your player does not start, follow the
> [recovery guide](https://ap30.ensui.dev/guides/recovery) instead.

| Date | Step | Result |
|---|---|---|
| 2026-11-17 | [Find a way into the loader](loader_entry.md) | hold D-pad Right and Power with USB connected; since 2027-01-01 also by software, from our own firmware |
| 2026-11-17 | Full backup of the readable flash, 476 MiB | the factory firmware was in both copies |
| 2026-11-17 | Write test: one unused sector, pattern, restore | reads back correctly |
| 2026-11-18 | Rewrite both firmware copies with their own bytes | identical afterwards |
| 2026-11-18 | [The hang test](hang_test.md) | recovery proven |
| 2026-11-24 | [The fallback test](fallback_test.md) | the second copy starts if the first fails its check |

## Measurements with our own programs

Once recovery was proven, small test programs could answer what the code and the manuals leave open. Each replaced only
the first firmware copy, and what was there before was put back. All results are from one player.

| Date | Step | Result |
|---|---|---|
| 2026-11-25 | [What the processor can do](processor_features.md) | Cortex-M3 r2p0, no memory protection on either core |
| 2026-11-25 | [Starting the second core](second_core_start.md) | ready in 36 µs, once power and bus clock are on |
| 2026-11-25 to 12-26 | [What a memory access costs](access_costs.md) | 200 MHz is about three times as fast as 48 |
| 2026-11-25 to 12-26 | [How the display draws](display_scan.md) | 59.95 Hz, from right to left |
| 2026-11-29, 12-21 | [Keys and wheel](keys_and_wheel.md) | the lowest steady value is the key; 12 clicks a turn |
| 2026-11-29, 12-27, 2027-01-02 | [When you plug in the cable](usb_power_arrives.md) | 4.5 s of silence, in the official firmware too; cause unknown |
| 2026-11-29, 11-30 | [What the audio lines do](audio_lines.md) | four of five known; no 4.4 mm detection found |
| 2026-11-30, 12-21 | [What kind of chip is the storage?](storage_chip.md) | SD 2.0, not eMMC |
| 2026-11-30, 12-06 | [Are the sample rates right?](sample_rates.md) | yes, except 176.4 kHz: 0.68 % fast |
| 2026-12-06 | [Whose microphone is it?](microphone.md) | the USB-audio chip's |
| 2026-12-21, 12-22 | [Why copying over USB is slow](usb_transfer.md) | room for one packet; about 4 MB/s |
| 2026-12-29 | [Does a write through a null pointer crash it?](null_writes.md) | no, the chip ignores it |

## Rules for tests on the device

1. **Back up before the first write**, and keep a copy on another machine.
2. **Write down what each outcome would mean before the test.** Afterwards it is easy to explain anything.
3. **Take the smallest step that can fail.** One unused sector before a whole slot; the same bytes before new ones.
4. **Never write outside the two firmware slots.** The loader lives in front of them, and it is the way back.
5. **Read back every write.**
6. **Stop at the first surprise.**
