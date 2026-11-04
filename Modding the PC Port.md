# Modding the PC port

The rules a data mod, or a tool that makes one, must keep on the 2001 PC port. The [Breath of Fire III wiki](https://raulcorreia7.github.io/bof3-wiki/) has the PlayStation's rules: start with its [Edit the game](https://raulcorreia7.github.io/bof3-wiki/guides/) guides and its [limits and pitfalls](https://raulcorreia7.github.io/bof3-wiki/guides/#limits-and-pitfalls). This page says which of those hold on the PC, and what the PC adds.

## What is easier on the PC

| PlayStation rule | On the PC |
|---|---|
| An EMI rebuild must keep the TOC, the preview word and the padding ([rebuilding an EMI](https://raulcorreia7.github.io/bof3-wiki/formats/conversion/#rebuilding-an-emi-archive)) | A `.DAT` has no TOC, preview word, padding or alignment. A chunk is a 16-byte header and its payload ([[DAT Files (PC port)]]). A rebuild keeps the chunk order, kinds and tags, and rewrites `size`. |
| A changed sprite bank must be compressed again to fit ([LZ77](https://raulcorreia7.github.io/bof3-wiki/formats/lz77/#writing-a-stream)) | The PC ships the arenas decompressed. Write plain bytes. |
| A file that grows needs the ISO directory and the disc file table rewritten ([disc file table](https://raulcorreia7.github.io/bof3-wiki/formats/exe/#the-disc-file-table)) | The PC reads each file whole, at any size. |
| Sectors must be sealed again ([sector sealing](https://raulcorreia7.github.io/bof3-wiki/formats/conversion/#sector-sealing)) | Loose files; the loader checks no hash. |

## What a PC mod must watch

**No bounds check.** The loader copies every kind-0 chunk straight to `0x803580 + tag`. A chunk larger than the gap to the next block silently overwrites that block. The usable size of a chunk is the distance from its tag to the next tag in use: message block `0x0000`, system pool `0x4000`, palettes `0x8000`, sprite arena `0x10000`, then `0xB0000`, `0xC0000`, the enemy block `0xC2000` and the map `0xC8000`. This makes the area message block's room 16 KB on the PC, much less than the US disc's 40 KB; check the tag map before a tool relies on that number.

**Pointers stay PlayStation addresses.** The `0x80xxxxxx` words inside data chunks were not relocated; the engine translates them at run time. A tool writes PlayStation-space addresses (Japanese layout, see [[EMI Files]]), never PC addresses.

**The tables are in the executable.** Items, abilities, shops, level growth, event battles and the new-game templates are in `BOF3.exe`, not in a `.DAT` ([[Game Data for Modders]]). The 9 `0x80117000` sections and every code section were dropped from the DATs, so editing those parts of an EMI has no effect on the PC.

**New files need an exe change.** The loader finds a `.DAT` by index in a 799-entry name table in `BOF3.exe` (`0x64F368`; 57 entries are empty). Replacing an existing file needs nothing else. Adding a new name does.

**Copies.** `FIRST.DAT` chunk 9 is the same data as `AFLDKWA.DAT`; change both. An enemy that appears in several areas has a copy in each area file ([[Game Data for Modders]]).

**Text.** PC text is a glyph index into the port's Chinese font, not the PlayStation encoding. The enemy names in the area files are 12 bytes. The PlayStation's warnings on message edits still hold: links between messages are offsets and go stale when a length changes ([edit text](https://raulcorreia7.github.io/bof3-wiki/guides/text/)).

**The PC's own edits.** The port already repainted 47 images and edited 14 sprite arenas ([[DAT Files (PC port)]]). A graphics tool compares against the player's installed files, not against the disc.

**Sound and music.** PC sound banks hold WAV samples, not VAB/VAG, and the music is MP3 in `BGM/`. The PlayStation's sound-bank rules apply only to building PC banks from a disc.

## In this project

This project loads data in layers: the base `DAT/` file, then any layer over it, chunk by chunk. A mod ships only the chunks it changes, as a layer, and never rewrites a base file. It also carries no game data: a layer built from a disc is built on the player's machine from the player's own disc. See [`mods.md`](https://github.com/kerokline/BreathOfFire3PCPort/blob/main/docs/mods.md) and [`asset-loading-path.md`](https://github.com/kerokline/BreathOfFire3PCPort/blob/main/docs/asset-loading-path.md).

Sprite scripts and frames can be edited, not only palettes: [`arena-edits.md`](https://github.com/kerokline/BreathOfFire3PCPort/blob/main/docs/arena-edits.md) decodes them.
