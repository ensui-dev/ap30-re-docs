# The decoders and where they come from

**Question:** the second core has ten decoder modules, and none carries a clear label. Which is which, who wrote them,
and are they the same in every release?

**Answer:** all ten are identified. At least seven are built on open-source decoders. And V1.7.8 went back to an
*older* generation of most of them.

[The second core](second_core.md) tells how the modules were found, and [Naming functions](../method/naming_functions.md)
how their functions got names. This page follows their identity and history. Results:
[The codec modules](https://ap30.ensui.dev/firmware/core_b_codecs#the-codec-modules).

## Step 1: which module plays what [AP30]

No single clue was enough, so several had to agree:

* **The first core chooses.** It turns the file type into a number, and the number into a module.
* **Each format has a helper** on the first core that reads the file's header. The helpers are easier to recognise.
* **Text left inside** some modules.
* **Known libraries.** Rockchip's compiled decoder libraries are in public copies of its development kit. Functions
  that are equal byte for byte settle the matter.
* **Elimination** for the last one, DSDIFF.

| Module | Format | How sure, and why |
|---|---|---|
| 71, 73, 74, 75, 77, 78 | MP3, AAC, WAV, OGG, ALAC, APE | many functions equal to a known library |
| 76, 79, 80 | FLAC, DSDIFF, DSF | the library exists, but in another build: same order and sizes, matching text |
| 72 | WMA | no library to compare with |

### The one without a reference

For WMA there was nothing to hold it against. It was identified by behaviour: it reads the ASF container, returns
Microsoft-style error codes, and holds the constants of SHA-1, DES and RC4, which protected WMA files need. All of its
355 functions had to be named by reading them.

### Tables that look like code

The AAC module ends with a constant table of 27,728 bytes. The disassembler had taken parts of it for code and made 29
functions out of it. In the WMA module it was 19. A decoder has large tables. Mark them as data *before* counting or
naming anything.

## Step 2: who wrote them

Names of files, version texts, header comments and typical constants point to the origin:

| Format | Built on | What gave it away |
|---|---|---|
| MP3 | libmad | the library's debug information names its source folder |
| AAC | Helix, by RealNetworks | comparison with the public source |
| WAV | libsndfile (ADPCM), Speex (noise suppression), kiss_fft | names and a version text in the library |
| OGG | Tremor, by Xiph | the headers |
| FLAC, ALAC, APE | FFmpeg, three different versions | comparison with the public source, version by version |
| DSD | probably parts of known DSD players [?] | constants |
| WMA | probably a Microsoft kit [?] | error codes and structure |

Versions, evidence and the open points:
[Third-party components](https://ap30.ensui.dev/firmware/third_party_components).

## Step 3: one history for two players

The modules are always linked to the same address. So the same source and compiler give the same bytes, and a plain
hash can tell whether two releases share a decoder. We compared the AP30 with all 26 official releases of the
Snowsky Echo Mini, which uses the same chip [AP30 + EM].

| When | What the bytes show |
|---|---|
| up to June 2026 | the Echo Mini carries older builds. Its V3.6.0 and V3.7.0 share up to 87 % of the second core's functions with the AP30's V1.7.8 |
| 2026-07-18 | Echo Mini V3.8.0 is built: **every** module is new. The share falls to 65 % |
| 2026-07-23 | the oldest AP30 image we have is built, five days later. Six of its modules are the *new* generation |
| 2026-08-19 | the AP30's factory firmware: two more are new, eight in all |
| 2026-10-19 | V1.7.8: MP3, WMA, OGG, FLAC, DSDIFF and DSF are back to the *old* generation |
| 2026-11-23 | V1.8.3: nine modules unchanged. FLAC is reworked for [gapless playback](gapless.md) |

A nice detail confirms the step back: the two early AP30 images carry 15 debug texts about seeking in FLAC files.
V1.7.8 has none of them.

The table per module is on the reference site:
[Module lineage](https://ap30.ensui.dev/firmware/core_b_codecs#module-lineage-across-releases).

## What it does not show

* **Why they went back.** V1.7.8 promised a fix for playback stutter. The older decoders may be that fix [?]. Only the
  same problem files on both versions could tell ([open questions](../log/open_questions.md)).
* **Who builds the modules.** Shared bytes show shared code, not who made it.
* **Three modules of V1.7.8** (WAV, ALAC, APE) match no Echo Mini release. They come from a build we have not seen.

## Lessons

* Equal bytes are the strongest evidence there is, and the cheapest. Hash first, read later.
* A higher version number does not mean newer code.
