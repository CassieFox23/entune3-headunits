# Roadmap

What these notes are for, what's being looked into next, and what isn't coming. What changed, and when, is in [CHANGELOG.md](CHANGELOG.md). Nothing here has a date. It's a hobby project.

## Aims

- Answer three questions about Toyota's US Entune 3.0 head units: which one you have, how it updates, and what runs inside.
- A source on every claim, and a plain "not checked" or "not known" where there isn't one.
- Plain words, for someone who has never opened a head unit.

## Being looked into

The questions the notes can't answer yet are in the README's [open questions](README.md#open-questions). The leads after those:

- **The E2 chip, from Renesas's own boards.** Linux and U-Boot have board files for Renesas's E2 development boards, Alt and SILK. They'd show how an E2 board wires its console, flash and storage. A public schematic for either would give the pin numbers the E2 manual leaves out. And the E2's pin table can be set beside the RZ/G1E's, row by row ([chips](docs/chips.md)).
- **Pioneer's source release.** Whether its boot code checks a signature before it starts the system, which serial port Dione's console uses, and what's in the apps archive, `App.zip`, which nobody has opened yet ([software](docs/software.md#pioneers-source-release)).
- **Bulletins not yet opened.** The flat-file sweep found Entune 3.0-era bulletins nobody has read. They're listed in [sources](docs/sources.md#the-flat-file-sweep).
- **A second tier's update file.** Its header gives the kernel's size, which can be set beside the four boards' kernels to test the Dione reading ([software](docs/software.md#which-board-is-the-corollas-audio-unit)).
- **A Panasonic update file.** None has been read yet. Whether it's locked like Pioneer's is the question.
- **The navigation unit's map data.** The scrambling over it is undone, but the KIWI container under it has no public reader. Reading it would mean writing one ([updates](docs/updates.md#under-the-xor-a-proprietary-kiwi-container)).

## Not coming

- Toyota firmware, update files or code, in here or linked from here.
- A tool that gets past the lock on the Audio unit's update file, or instructions for one ([rights](docs/rights.md)).
- Copies of the chip makers' manuals. The references link to them.
- Anything that needs a VIN.
