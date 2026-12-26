# Evidence and tags

A reverse-engineering note is only useful if you can tell a measurement from a hunch. Every claim here carries a tag.

| Tag | Meaning | How far to trust it |
|---|---|---|
| **[AP30]** | read in the AP30's firmware or loader code, with the version named (V1.7.8 unless stated) | high for "the code does this", not for "the chip does this" |
| **[measured]** | seen on a real AP30, with the date | high, but one unit |
| **[AP30 photo]** | read from a photo of the opened board | high for markings, medium for traces |
| **[TRM]** / **[DS]** | the chip's reference manual or a datasheet | high; documents have errors too |
| **[EVK]** | Rockchip's reference board or its documents | a hint: the AP30 may differ |
| **[EM]** | found on the Snowsky Echo Mini, a sister device | a hint until checked on the AP30 |
| **[WEB]** | a public source, linked | depends on the source |
| **[?]** | a guess or an open point | do not build on it |

## When two sources disagree

A measurement beats code, code beats documents, and documents beat memory. The internal storage is an example. The loader
answers "Samsung eMMC" when asked. The chip on the board is marked as a Titan Micro part, and the driver talks to it
with the SD protocol. So the storage is an SD NAND, and the loader's answer is probably a default text [?].

## Status words for parts and connections

* **identified**: marking and other evidence agree. **candidate**: a plausible part number, not confirmed.
  **unknown**: we do not know.
* **confirmed** connection: firmware behaviour or a measurement proves it. **inferred**: at least one end is a guess.

## What is never published

* Decompiled or disassembled vendor code, including the source of the [matching rebuild](../matching/README.md).
* Source code or text from Rockchip's SDK. Copies circulate without a licence, so we use them only to check facts, and
  describe those facts in our own words.
* Firmware images, flash dumps, extracted pictures and fonts.
* Serial numbers, lot codes and anything personal.
