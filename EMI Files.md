# EMI files and the PC port

Almost everything in Breath of Fire III that is not the boot executable lives in `.EMI` files under `BIN/` on the PlayStation disc: code overlays, maps, scripts, sprites, textures, sound banks and music. The 2001 Chinese PC port repackaged 742 of the Japanese disc's 880 EMIs as `DAT/*.DAT`. The PSP release carries the same data in its own containers.

**For the EMI format itself, read the [Breath of Fire III wiki](https://raulcorreia7.github.io/bof3-wiki/).** It documents the US disc in depth:

| Subject | Page |
|---|---|
| The container: header, TOC entries, padding, entry types, load argument, slot ids, loader chain, archive shapes | [EMI container](https://raulcorreia7.github.io/bof3-wiki/formats/emi/) |
| Type-1 compression, decoding and writing | [Type-1 LZ77 payload](https://raulcorreia7.github.io/bof3-wiki/formats/lz77/) |
| Area data: message bank, cell grid, script bank, scene table, enemy records, palette arena, map bundle | [Area formats](https://raulcorreia7.github.io/bof3-wiki/formats/area/) |
| Images, VRAM rectangles, palettes | [Graphics formats](https://raulcorreia7.github.io/bof3-wiki/formats/graphics/) |
| Party sprite banks | [Character bank](https://raulcorreia7.github.io/bof3-wiki/formats/character/) |
| Sound banks, cue records, sequences, XA | [Audio formats](https://raulcorreia7.github.io/bof3-wiki/formats/audio/) |
| Directories, file families, the disc file table | [Disc and files](https://raulcorreia7.github.io/bof3-wiki/formats/disc/), [Executables](https://raulcorreia7.github.io/bof3-wiki/formats/exe/) |
| Rebuilding an EMI, sector sealing, conversion | [Converting game data](https://raulcorreia7.github.io/bof3-wiki/formats/conversion/) |

This page gives only what a reader of that wiki needs to apply it to the PC port: the address differences between the discs, and what the port did to each kind of section. The PC container is on [[DAT Files (PC port)]].

## Japanese and US addresses

That wiki gives US addresses (SLUS-00422). The PC port was built from the Japanese disc (SLPS-00990), and the Japanese build puts many things at other addresses. Many differences are one of a few constant shifts. Tables inside code sections move by other amounts; [`tables.toml`](https://github.com/kerokline/BreathOfFire3PCPort/blob/main/tables.toml) gives each table's address on every build.

| Region of memory | Japanese address = US address ... | Example (JP / US) |
|---|---|---|
| Low-RAM area data (cell grid, palette arena, party sprite arena) | `- 0x8000` | sprite arena `0x80033800` / `0x8003B800`; palette `0x8002D800` / `0x80035800` |
| The system message pool | `- 0x6000` | `0x80014000` / `0x8001A000` |
| The boot executable's start (it is 0x3000 bytes larger and ends at the same address) | `- 0x3000` | `0x80093800` / `0x80096800` |
| The save block and the variables beside it | `- 4` | save block `0x801448D4` / `0x801448D8` |
| `0x800D3800` and above (script bank, scene table, enemy block, map bundle) | the same | |

Text is the other difference. The Japanese name fields are 8 bytes, the US ones 12, and the PC ones 16, so every record that holds a name has a longer stride on the US disc and a longer one again on the PC ([[Game Data for Modders]]).

## What the PC port did to each kind of section

| EMI section | On the PC |
|---|---|
| Type 0, data | A kind-0 chunk, copied into one data arena by offset (a "tag"), not by address. The pointers inside the data stay PlayStation addresses and are translated at run time. |
| Type 0, code (542 sections) | **Dropped.** The overlays were recompiled into `BOF3.exe`. Every table that sits inside a code section (items, abilities, event battles, chapter vtables, the `GAME.EMI` tables) is now in the executable's data. |
| Type 1, compressed sprite arena | A kind-0 chunk, **already decompressed**. The PC never runs the LZ77 decoder. Decoding the 65 disc streams and comparing them with the PC's and the PSP's decompressed copies gives byte identity in 64 of 65. The 65th, `BPLD27A`, was edited differently by each port. |
| Type 3, image | A kind-1 chunk, same bytes, same destination word. 47 images differ from the Japanese disc, each a repaint of whole tiles. |
| Types 6 / 8 / 7, sound bank | One kind-2 chunk with the samples decoded to WAV. |
| Types 6 / 10 / 7, sequenced music | **Dropped.** The port plays MP3 renders from `BGM/`. |
| The `0x80117000` sections (9 areas) | **Dropped** with the code. Eight look like data; editing them on the PC has no effect. |

By family, the Japanese EMIs with no `.DAT` are the 81 `BGM*` music files, 19 `SCENA` chapters, 18 `PLP` character modules, 10 `MAGIC` effect modules, 5 `SCE*` files and a few singletons: all of them code or music.

## What we know that the PlayStation wiki marks open

These findings come from this project's work and are offered upstream:

- **The sprite bank's inner format.** A party member's bank is four `u32` offsets: the image table, the palette, the animation scripts and the 3-byte frame entries. A script is a frame count and a step count, then `steps` x (hold ticks, frame) or a jump (`>= 0x80`), then the frames. A frame is a count byte and that many 5-byte sprite parts. This is read from the code that walks it (`Sprite_SetFrameQueueUpload`). See [`arena-edits.md`](https://github.com/kerokline/BreathOfFire3PCPort/blob/main/docs/arena-edits.md).
- **The single-bank `BPLCHAR` files.** `DRG*`, `RYU*`, `REI*`, `RT*`, `PAPY*` and `CRYU*` carry one bank at one party slot's address, each slot one address.

## Sources

Measured on the discs and the PC install: [BreathOfFire3Recomp](https://github.com/kerokline/BreathOfFire3Recomp) (the archival PlayStation project; [`EMI_TYPES.md`](https://github.com/kerokline/BreathOfFire3Recomp/blob/main/docs/EMI_TYPES.md), [`OVERLAY_HEADERS.md`](https://github.com/kerokline/BreathOfFire3Recomp/blob/main/docs/OVERLAY_HEADERS.md), [`LOADER_RECORDS.md`](https://github.com/kerokline/BreathOfFire3Recomp/blob/main/docs/LOADER_RECORDS.md), [`regional-builds.md`](https://github.com/kerokline/BreathOfFire3Recomp/blob/main/docs/regional-builds.md)) and [BreathOfFire3PCPort](https://github.com/kerokline/BreathOfFire3PCPort) ([`DAT_CONTAINER.md`](https://github.com/kerokline/BreathOfFire3PCPort/blob/main/docs/DAT_CONTAINER.md), [`type1-compression.md`](https://github.com/kerokline/BreathOfFire3PCPort/blob/main/docs/type1-compression.md), [`disc-data-inventory.md`](https://github.com/kerokline/BreathOfFire3PCPort/blob/main/docs/disc-data-inventory.md)). The community [BoF3 Data Doc](https://glitcheddragon-dev.github.io/BoF3-Data-Doc/DataStructures/1_TheEmiFiles.html) first wrote up the container.

Conventions: numbers are hexadecimal when prefixed `0x`; "JP" and "US" name the PlayStation releases. No bytes of the game appear on these pages, only structure, offsets and counts.
