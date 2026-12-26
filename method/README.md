# Method

The work went from the outside in. Each step made the next one safer or faster.

```mermaid
flowchart TD
  A[Update image: container and sections] --> B[Repack it byte for byte]
  A --> C[Ghidra project with the real memory map]
  C --> D[Name the resident code]
  D --> E[Name overlays, decoders, games]
  B --> F[First harmless change on the player]
  D --> G[Find the ways into the loader]
  G --> H[Full backup, then write tests]
  H --> I[Hang test: recovery proven]
  I --> J[Own test programs on the device]
  E --> K[Matching rebuild]
  L[Teardown photos] --> M[Board tables and KiCad]
  J --> M
```

## The principles

1. **Read before you write.** The whole internal flash was backed up before anything was written to the player.
2. **Prove the way back first.** Before running any code of our own, we broke the firmware on purpose and recovered it
   ([the hang test](../experiments/hang_test.md)).
3. **Make checks mechanical.** "The parser is right" means the image rebuilds to the same bytes. "The analysis did not
   change the program" means the hashes still agree. A check that a script can run gets run every time.
4. **Say how you know.** Code, measurement, datasheet, another device, or a guess: each claim carries a
   [tag](evidence.md).
5. **Keep it reproducible.** The Ghidra project is built from text files by scripts. Deleting it costs three minutes.
6. **Log the mistakes.** Wrong names and wrong conclusions are recorded with their cause ([list](mistakes.md)). Many
   point at a weakness in a tool, and fixing the tool fixes the next ten.

## Pages

* [Evidence and tags](evidence.md)
* [Tools](tools.md)
* [Ghidra workflow](ghidra_workflow.md)
* [Naming every function](naming_functions.md)
* [Cross-checking](cross_checking.md)
* [What we got wrong](mistakes.md)
