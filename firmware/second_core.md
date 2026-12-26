# The second core

**Question:** the chip has two Cortex-M3 processors. What does the second one do?

**Answer:** it decodes audio, and nothing else. The first core reads files, draws the screen and feeds the DAC. The full
description is on [Second-core codecs](https://ap30.ensui.dev/firmware/core_b_codecs).

## Clues

1. Ten sections are linked at 0x01000000, far from all other code. 
2. The first core loads one of them, writes to a reset register and waits for a message.
3. Both sides use the block that the chip manual calls the *mailbox*: four channels each way, a command word and a data
   word.

## Which module is which decoder?

Text inside some modules gives it away. For others there was only the file-type number that the first core used to pick
them. Library matching settled it: compiled decoder libraries fit modules 77 (ALAC), 78 (APE) and 80 (DSF), which left
79 for DSDIFF ([how](../method/naming_functions.md#phase-3-the-decoders)).

## Reading the protocol from both ends

```mermaid
sequenceDiagram
  participant A as First core
  participant B as Second core
  A->>B: open
  B->>A: read / seek / tell (file requests)
  A-->>B: data
  B->>A: open complete, or error
  loop every block
    A->>B: decode
    B->>A: file requests as needed
    B->>A: block ready
  end
  A->>B: seek (milliseconds) or close
```

The second core cannot reach the storage. It asks the first one for every byte. The front ends on the first core gave
the commands, and the runtime on the second core gave the file requests. Work on the Echo Mini had described the same
protocol from outside, and the numbers agree ([Cross-checking](../method/cross_checking.md#with-the-echo-mini)).

## A by-product: the family tree

The modules are always linked at the same address. Identical source and compiler therefore give identical bytes, which
makes them easy to compare between products and releases. Most of the AP30's modules are byte-identical to one in some
Echo Mini release. V1.7.8 even went *back* to an older generation for most decoders
([Version comparison](version_comparison.md)).
