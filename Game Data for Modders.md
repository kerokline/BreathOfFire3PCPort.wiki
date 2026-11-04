# Game data for modders (PC port)

What you need to know to change the game's data on the 2001 PC port: where each kind of data lives on the PC, how the PC's records differ from the PlayStation's, the PC save files, and the PC-only behaviour that a mod can meet. The record layouts themselves are documented for the US PlayStation disc on the [Breath of Fire III wiki](https://raulcorreia7.github.io/bof3-wiki/); this page links to them and gives the PC difference. It quotes no game values.

How to read the PlayStation pages for the PC: the PC was built from the Japanese disc, so first apply the address shifts on [[EMI Files]], then the name-width rule below.

## 1. Where things are on the PC

| Thing | PlayStation (see) | PC |
|---|---|---|
| Item, ability, shop and level-growth tables | `GAME.EMI` section 0 ([game records](https://raulcorreia7.github.io/bof3-wiki/data/records/#gameemi-fixed-tables)) | `BOF3.exe` `.data`; [`tables.toml`](https://github.com/kerokline/BreathOfFire3PCPort/blob/main/tables.toml) gives each table's PC address and those on every disc build |
| Event-battle records, chapter vtables, the boss tables | code sections of `GAME.EMI` and the battle engine | `BOF3.exe` `.data` |
| New-game character templates | `START.EMI` | `BOF3.exe` (the `START` code was dropped) |
| An area's enemies and encounter rows | `AREAnnn.EMI`, `0x800E4000` ([enemy records](https://raulcorreia7.github.io/bof3-wiki/formats/area/#0x800e4000-encounters-and-enemy-records)) | `DAT/AREAnnn.DAT`, kind-0 chunk tag `0xC2000`, 1,192 bytes |
| Area messages | `AREAnnn.EMI`, `0x80010000` | `DAT/AREAnnn.DAT`, tag `0x0000`, Chinese text |
| The system message pool (item descriptions) | `0x80014000` JP, `0x8001A000` US | `FIRST.DAT` and the battle files, tag `0x4000`, loaded at `0x807580` |
| Area event logic, boss scripts, chapters | code overlays | compiled into `BOF3.exe` |
| Music | sequenced, in `BGM*.EMI` | MP3 files in `BGM/` |

A data mod to anything that sat inside a code section is a change to `BOF3.exe`'s data on the PC, not to a `.DAT`.

## 2. PC addresses

| What | PC |
|---|---|
| Data arena (every kind-0 chunk lands at `0x803580 + tag`) | `0x803580` |
| System message pool | `0x807580` |
| Area enemy block (tag `0xC2000`) | `0x8C5580` |
| Live save block | `0x9039E0` |
| Character records (block `+0x90`) | `0x903A70` |
| Scenario state, chapter byte first | `0x8034E0` |
| Story flags | `0x904030` |
| Condition rows | `0x903F90` |
| Inventory (`+0x80` per category) | `0x904154` |
| Key items | `0x904554` |
| Skill note | `0x904574` |
| Battle totals | `0x904AA0` |
| Event-battle byte | `0x904AAA` |
| Enemy battle objects | `0x93B960 + 0x128 * n` |

Every function and variable this project has named is in [`symbols.toml`](https://github.com/kerokline/BreathOfFire3PCPort/blob/main/symbols.toml).

## 3. How the PC's records differ

**Names are wider.** Name fields are 8 bytes on the Japanese disc, 12 on the US disc and 16 on the PC. Every item and ability record is therefore 8 bytes longer on the PC than on the Japanese disc, and every field after the name moves by 8.

**The enemy record.** In the area enemy block the name grew from 8 to 12 bytes, so a record is `0x8C` bytes instead of `0x88`, and each field after the name is 4 bytes later than on the Japanese disc. Everything outside the names is byte-equal across every build. The block is eight 9-byte encounter rows, then eight records starting at block `+0x48`.

**The character record.** Still `0xA4` bytes. The name grew from 5 to 9 bytes, and every later field is 4 bytes later. See [the character record](https://raulcorreia7.github.io/bof3-wiki/data/records/#the-character-record).

**Battle objects.** An enemy's battle object is `0x118` bytes on the PlayStation and `0x128` on the PC (its name is 16 bytes). A party member's is `0x140` and `0x14C`. Add `0x10` to a PlayStation enemy-object offset past the name.

**Text.** PC text is an index into the port's Chinese font, not GBK and not the PlayStation encoding: a byte `b` from `0x21` to `0x7F` is glyph `b - 0x26`, and a pair `b0 b1` with `b0` from `0x80` is glyph `((b0 & 0x7F) << 8) + b1`. Bytes up to `0x20` are control codes; [`dialogue-localisation.md`](https://github.com/kerokline/BreathOfFire3PCPort/blob/main/docs/dialogue-localisation.md) lists the PC's. For the PlayStation encoding, see [game text](https://raulcorreia7.github.io/bof3-wiki/data/text/).

## 4. PC save files

| | PC |
|---|---|
| Files | `BISLPS0X.DAT` in the game folder, `X` one hex digit: 16 slots, `0` to `F` |
| Size | `0x12B0` bytes: the PlayStation's `0x10B0`-byte game block from offset 0, zero padded. No memory-card header and no icons |
| Checksum | the PlayStation's: a u16 byte sum at block `+0x70`, with the word itself excluded. There is no `+0x200` card frame on the PC, so the checksum is at file `+0x70` |
| Summary | `0x1C` bytes at file `0xCA0`, read for the slot list |
| F12 | the original port's quicksave: it writes slot 0 at once, anywhere, also in a battle. The save holds the field position, so a load after a battle save puts the party in the field, out of the fight |

The original port does not show a save to a new slot in the save menu until the game restarts. The data is safe. This project repairs the display. Names do not convert between the PC and the PlayStation, because the name fields differ in width and encoding. For the PlayStation side, see [memory card save](https://raulcorreia7.github.io/bof3-wiki/formats/save/) and [saving and loading](https://raulcorreia7.github.io/bof3-wiki/systems/saving/).

## 5. PC-only behaviour a mod can meet

**State the PlayStation resets by reloading.** On the PlayStation the battle objects live inside the battle overlay, which is read from the disc again on every battle. The PC keeps them in static memory. Anything the PlayStation clears only by reloading stays set on the PC. The known case is the enemy AI rows' "fired" bit (object `+0xE1` on the PlayStation, `+0xF1` on the PC): the PC never cleared it, so an AI row that fired in one fight did not fire in a later fight in the same slot. The Volt that pays extra EXP when hit by lightning is the example. This project repairs it ([DIV-0082](https://github.com/kerokline/BreathOfFire3PCPort/blob/main/docs/DIVERGENCE.md)).

**No bounds checks on data.** See [[Modding the PC Port]].

## 6. Findings not yet on the PlayStation wiki

These were measured in this project and its archival sibling. They hold on the PlayStation and the PC alike unless a line says otherwise.

**Enemy AI rows.** Each enemy record has four 16-byte rows:

```
+0   condition code
+1   change kind (1..7: scale a stat, set a resistance byte, change the action odds, ...)
+2   mask (which stat, or which element)
+3   value (a factor in tenths; the level case uses its square)
+4   action-odds index to switch to
+6   u16 message id shown when the row fires
+8   eight ability ids that replace the record's list
```

Conditions come in two families: tested before the enemy's turn (HP below a quarter or a half, AP low, one enemy left, the turn counter even, odd or a multiple of three, a party member's level far above, every other row fired) and tested after a hit (hit by an element, hit by an ability or an attack, HP at or below the damage just taken). Rows apply in order 0..3, each overwriting the odds and the ability list, so a later row wins. A row fires once, except the "every time" element conditions (`0x21..0x24`). Condition `0x63` is an unused row. The rows sit at record `+0x34` on the PlayStation and `+0x38` on the PC. Decoder: [`tools/enemy_ai.py`](https://github.com/kerokline/BreathOfFire3PCPort/blob/main/tools/enemy_ai.py).

**The kind byte.** Record `+0x84` (PC `+0x88`) is 0 for an ordinary enemy, otherwise an index into a 63-entry table of per-frame enemy scripts. A kind is an identity tied to its own file's art, sounds and tables: an ordinary enemy given a boss kind runs that kind's script.

**Affinities are ladder indexes.** The nine affinity classes are indexes into percentage ladders, and there are three ladders. The five elements share one (neutral at class 2; a multi-element hit sums the classes), holy has its own (neutral at 5), and psionic, status and death share a third (neutral at 2; the highest bit wins). One step is a different size of change in each column.

**Enemies are copied, not shared.** The enemy block is per area. Over the 200 areas there are 448 filled slots but only 175 distinct records, so a change to one enemy must be made in every area that carries it. The slot is also an identity: it selects the enemy's sounds in `ENEMYnnn.EMI` (the eight-slot sound set for `AREAnnn`, keyed by the area number) and the row of its AI.

**Event battles.** A fight is an event battle when the event-battle byte is not zero. Its 4-byte record, one of 56:

```
+0  battle flags, copied to the battle's flag byte (bit 6 keeps the field music)
+1  the party's formation (where the members stand)
+2  an encounter row of the CURRENT AREA: which of the area's enemies appear
+3  an index into a table of (battle file, music track) pairs
```

So a boss fight's enemies are not in its record or in its boss file: they come from the area the fight starts in, and a boss must be started from the area whose table holds it. The byte is set by one function, and only the scenario chapters call it.

**Searchable spots.** 517 records across the 200 areas (395 of them already empty spots), reached from a constant table, 8 bytes each: x cell, y cell, a flags byte (bit `0x80` runs along y), run length (0 disables the record), the bit in the item-spot flags (`0xFF`: no flag, so repeatable), the item id (or zenny divided by 40 when the category is `0xFF`), the inventory category, and a zero byte.

**Steal.** The steal roll is in the Pilfer and Steal effect overlays, not the battle engine. It takes the enemy's first drop row and clears it. See [`STEAL.md`](https://github.com/kerokline/BreathOfFire3Recomp/blob/main/docs/STEAL.md).

**Consumable flag bits**, from the code that reads them (`Item_CanUse`): bit 0 usable in the field, 1 usable in battle, 2 no hit animation, 3 cannot be sold, 4 targets a group, 5 targets another, 6 the player chooses, 7 targets all.

## 7. Not where you might look, on the PC

- **The tables are in the executable.** Items, abilities, shops, level growth, the event battles, the chapter tables and the new-game templates were all inside code sections, and the port compiled them into `BOF3.exe`. A `.DAT` edit does not reach them.
- **Enemy stats are in the area file**, and `ENEMYnnn` holds only sound.
- **Boss line-ups are the current area's encounter rows.**
- **Music is MP3 in `BGM/`.** A song byte selects a track; a file name with an `N` suffix plays once instead of looping.

Sources: [`tables.toml`](https://github.com/kerokline/BreathOfFire3PCPort/blob/main/tables.toml), [`save-files.md`](https://github.com/kerokline/BreathOfFire3PCPort/blob/main/docs/save-files.md), [`save-interchange.md`](https://github.com/kerokline/BreathOfFire3PCPort/blob/main/docs/save-interchange.md), [`enemy_ai_data.md`](https://github.com/kerokline/BreathOfFire3PCPort/blob/main/docs/enemy_ai_data.md), [`battle_flow.md`](https://github.com/kerokline/BreathOfFire3PCPort/blob/main/docs/battle_flow.md), [`dialogue-localisation.md`](https://github.com/kerokline/BreathOfFire3PCPort/blob/main/docs/dialogue-localisation.md), [`DAT_CONTAINER.md`](https://github.com/kerokline/BreathOfFire3PCPort/blob/main/docs/DAT_CONTAINER.md); in the archival repo [`WORLD_ITEMS.md`](https://github.com/kerokline/BreathOfFire3Recomp/blob/main/docs/WORLD_ITEMS.md), [`TEXT_TABLES.md`](https://github.com/kerokline/BreathOfFire3Recomp/blob/main/docs/TEXT_TABLES.md), [`STEAL.md`](https://github.com/kerokline/BreathOfFire3Recomp/blob/main/docs/STEAL.md).
