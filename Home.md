Welcome to the BreathOfFire3PCPort wiki!

This project started from wanting using Breath of Fire 3 as a language learning tool (using my nostalgia for the game to help push me through Japanese studies), which evolved into decoding the EMI font files to figure out what Kanji the game was supposed to be rendering, which eventually led to this PC overhaul. 

What I found was that the EMI files were poorly understood. Lots of people have taken stabs in the past at understanding pieces, but finding any specific bit of knowledge was hard (lots of digging through gamefaqs boards, github repos, reddit posts, etc.). So, I want to use this wiki to consolidate and document what I've found.

**Where to read about the game itself.** The [Breath of Fire III wiki](https://raulcorreia7.github.io/bof3-wiki/) documents the US PlayStation disc in depth: the EMI container, the area formats, graphics, audio, records, battle and the runtime. It is the reference for anything general about the game. This wiki covers only what the **2001 Chinese PC port** (`BOF3.exe`) does differently, and what a modder of the PC version must know:

* [[EMI Files]]: how the PC port's data relates to the PlayStation EMIs, and the address differences between the Japanese and US discs.
* [[DAT Files (PC port)]]: the PC's own data container.
* [[Game Data for Modders]]: where the game's data lives on the PC, the PC save files, and the PC-only behaviour.
* [[Modding the PC Port]]: the rules a mod or a modding tool for the PC must keep.

The decompilation process has been a chance for me to learn more about this game I've loved forever - to find in-jokes and debug notes, workarounds for the psx limitations, see the seams that tied this thing together and shed light into systems that always seemed opaque. I hope others can make use of it as well.