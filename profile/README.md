# Silicon Arcade

Silicon Arcade is where the machines of the eighties like the BBC Micro get taken apart and
rebuilt as software. It is the home of **6502 Construction Set**, a two-volume
build-along in Rust: the first volume builds a cycle-accurate 6502 processor
from the datasheet up, and the second builds a machine compatible with the BBC
Model B on top of it. Thirty builds, starting at `LDA #$48` and culminating in
a game of chess.

This org holds the code that supports the books, not the books themselves.
Repositories appear here as the material they belong to is published, so expect
it to be sparse for now and to fill out as the volumes land. 

The first is
[**build-01-start**](https://github.com/Silicon-Arcade/build-01-start) — the
scaffold Build 1 begins from, so that anyone reading the free chapters can run
the code rather than only read it. Five opcodes, a 64 KB bus, a memory-mapped
output port, four unit tests, and no dependencies.

Three chapters and an essay are free to read in full at
[**silicon-arcade.com**](https://silicon-arcade.com/?utm_source=github&utm_medium=profile&utm_campaign=org-profile), alongside an animated
episode that steps a 6502 through its first program one instruction at a time,
with the registers and memory changing as it goes.

If you are starting with the second book and want the code from the first book
then start with [**book2-start**](https://github.com/Silicon-Arcade/book2-start).

## Trademarks and independence

This repository, the emulators it holds and the books they accompany,
*6502 Construction Set* and *BBC Micro Expansion Set*, are independent
work. They are not affiliated with, authorized by, endorsed by, or
connected to the British Broadcasting Corporation, Acorn Computers, MOS
Technology, their successors in title, or the owner of any other name
used here.

Product and company names used here are the trademarks or registered
trademarks of their respective owners. Among them are BBC and BBC Micro,
Acorn and Acornsoft; MOS Technology, Rockwell, Motorola, Mullard and
Texas Instruments; Rust and OpenGL; and Microchess, *Elite* and any other
programs or games we reference. They appear here editorially, to identify
the machines, chips and software described. No claim is made to any of
them.

No proprietary ROM images or commercial software are distributed with
this repository. The BBC emulator runs the Acorn operating system and
BASIC ROMs you supply yourself; the HostFS ROM it also uses is built by
this project. Obtaining those ROMs, and the right to use them, is your
responsibility.

Third-party programs that the books work with are not included either.
Klaus Dormann's 6502 test suites and Peter Jennings's Microchess (1976)
are covered in Book 1, Builds 26 and 30, which say where to get them.

*Elite* was written by Ian Bell and David Braben and published by
Acornsoft in 1984. Book 2's Build 21 works from Elite-A, Angus Duggan's
1997 extension of it. Rights in all of these programs belong to their
respective authors and rights holders.
