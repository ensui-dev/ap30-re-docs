# Gapless playback

**Question:** V1.8.3 promises gapless playback. Is it really without a gap, and for which files?

**Answer:** yes, but only from one FLAC file to the next, and only when both have the same sample rate, bit depth and
channel count. There the join has no missing and no added samples by design [AP30 V1.8.3, code]. A listening test on a
player agreed with every prediction [measured, 2026-11-25, one unit].

The full table of cases is on the reference site:
[Gapless playback (V1.8.3)](https://ap30.ensui.dev/firmware/audio_playback#gapless-playback-v183). This page is about
how we got there.

## Where to look

The [version comparison](version_comparison.md) had already narrowed it down. Nine of the ten decoders were the same
bytes as in V1.7.8. Only the FLAC decoder had changed, together with the code on the first core that feeds it. The text
table was unchanged too, so there could be no new menu item [AP30].

That gave two predictions before reading any new code: only FLAC can be gapless, and nobody can switch it off.

## How it works [AP30 V1.8.3, code]

The trick is that the decoder never learns that a track has ended.

1. While a FLAC file plays, the first core watches how much of it is still unread. Below **128 KiB** it looks up the
   next file, with the same list logic as a normal track change.
2. It opens that file and compares rate, channels and bit depth. The total length must be known.
3. If all agree, it skips the new file's header. From then on it serves the second core **one long file**: the rest of
   the first track, then the audio of the next one.
4. A small shared block tells the second core that the file and its number of samples have become longer.
5. The title and the clock switch once the second core has read more than 8 KiB past the join.

The decoder, its buffers and the stream to the DAC just keep running. The fade that normally covers the last moments of
a track is skipped. FLAC adds no padding, so nothing has to be trimmed.

A whole album becomes one long stream this way. An enable flag exists, but it is fixed to "on", and the one routine
meant to change it is never called.

## The test [measured, 2026-11-25]

Music is poor test material: a short gap in a quiet passage is easy to miss. So we made our own.

* **One continuous signal**, a 441 Hz tone with quiet noise, cut into three files of about 20 seconds. If the join is
  perfect, you hear one unbroken tone. The noise keeps the FLAC files at a realistic size.
* **Cuts at odd places.** The cuts do not fall on the end of a FLAC block, so a player that rounds to whole blocks would
  be heard.
* **One change per set.** Between files 1 and 2 exactly one property changes. Files 2 and 3 are alike, so the second
  join is the control inside the same set.
* **Predictions first.** They were written down from the code before listening.

The files were played in order from internal storage, from the file browser, with shuffle off. The joins were judged by
ear.

| Set | File 1 to 2 | File 2 to 3 |
|---|---|---|
| FLAC 16 bit / 44.1 kHz, all alike | gapless | gapless |
| FLAC 24 bit / 96 kHz, all alike | gapless | gapless |
| FLAC, 44.1 to 48 kHz | gap | gapless |
| FLAC, 16 to 24 bit | gap | gapless |
| FLAC, stereo to mono | gap | gapless |
| MP3, 320 kbit/s | gap | gap |
| WAV, 16 bit / 44.1 kHz | gap | gap |

All 14 joins came out as predicted.

## What it does not show

* **The length of a gap.** It was heard, not recorded. "No missing samples" comes from the code; the ear only confirms
  that nothing is noticeable.
* **Other sources.** This set was not played from a microSD card or from the library. The code treats them alike.
* **The edges.** The code suggests that the title switches a little early, and that the time can be wrong after a seek
  in a track that started without a gap. Neither has been tried
  ([known bugs](https://ap30.ensui.dev/firmware/known_bugs#playback-engine-eq-and-now-playing-screen)).
* **High rates.** At 24/96 and 24/192 the 128 KiB last only about 0.15 to 0.4 seconds. A busy moment might miss the
  chance [?]. The 24/96 set did not.

## Lessons

* Comparing two versions first saved most of the reading.
* Put the control inside the test. A set with one gap and one clean join proves that the listener can tell them apart.
