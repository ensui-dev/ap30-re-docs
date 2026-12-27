# Firmware studies

Each page follows one question from the first clue to the answer. For the results themselves, see the
[firmware section of the AP30 docs](https://ap30.ensui.dev/firmware/).

| Study | The question |
|---|---|
| [The image format](image_format.md) | What is in `HIFIYF18.IMG`, and can we rebuild it exactly? |
| [The boot loader](boot_loader.md) | What runs before the firmware, and how do you read code that no update contains? |
| [The second core](second_core.md) | What does the second processor do, and how do the two talk? |
| [The library rebuild](library_rebuild.md) | Why does the player rebuild its library after some restarts? |
| [Version comparison](version_comparison.md) | What did each release really change? |
| [Gapless playback](gapless.md) | Is V1.8.3 really gapless, and for which files? |
| [The decoders](decoders.md) | Which decoder is which, who wrote it, and is it the same in every release? |
| [The games](games.md) | How do you find 33 games when the menu shows 29? |
| [Settings and favourites](settings_and_favourites.md) | Where are the settings, and why do favourites disappear? |

All of them use V1.7.8 unless they name another version. Addresses are the ones the code runs at.
