# Device experiments

These tests answer one practical question: **if our own firmware does not start, can the player be saved?** Until the
answer was yes, no code of our own went onto it.

> **Do not repeat these to "check" them.** They write to the player's flash. If your player does not start, follow the
> [recovery guide](https://ap30.ensui.dev/guides/recovery) instead.

| Date | Step | Result |
|---|---|---|
| 2026-11-17 | [Find a way into the loader](loader_entry.md) | hold D-pad Right and Power with USB connected |
| 2026-11-17 | Full backup of the readable flash, 476 MiB | the factory firmware was in both copies |
| 2026-11-17 | Write test: one unused sector, pattern, restore | reads back correctly |
| 2026-11-18 | Rewrite both firmware copies with their own bytes | identical afterwards |
| 2026-11-18 | [The hang test](hang_test.md) | recovery proven |
| 2026-11-24 | [The fallback test](fallback_test.md) | the second copy starts if the first fails its check |

## Rules for tests on the device

1. **Back up before the first write**, and keep a copy on another machine.
2. **Write down what each outcome would mean before the test.** Afterwards it is easy to explain anything.
3. **Take the smallest step that can fail.** One unused sector before a whole slot; the same bytes before new ones.
4. **Never write outside the two firmware slots.** The loader lives in front of them, and it is the way back.
5. **Read back every write.**
6. **Stop at the first surprise.**
