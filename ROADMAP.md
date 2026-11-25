# Roadmap

What these notes are for, what's being looked into next, and what isn't coming. The checkpoints reached and next are in [MILESTONES.md](MILESTONES.md). What changed, and when, is in [CHANGELOG.md](CHANGELOG.md). Nothing here has a date. It's a hobby project.

## Aims

- Answer four questions about Toyota's US Entune 3.0 head units. Which one is in a car, and who built it? How does it update, and what's inside the update file? What software runs on it, and on what chip? What do the licences and the law let an owner do?
- A source on every claim, and a plain "not checked" or "not known" where there isn't one.
- Plain words, for someone who has never opened a head unit.

## Being looked into

The questions the notes can't answer yet are in the README's [open questions](README.md#open-questions). The leads after those:

- **Dione's console pins.** Dione's console is SCIF0, but its U-Boot sets the pins with raw register values. Decoding them against the E2 manual's pin controller section would say which pins carry it ([chips](docs/chips.md#renesass-own-e2-boards)).
- **The E2's ball map.** The E2's pin table matches the RZ/G1E's row for row, but no E2 ball map or board schematic has turned up. SILK's circuit manual was once on Renesas's site ([chips](docs/chips.md#renesass-own-e2-boards)).
- **Pioneer's source release.** Whether its boot code checks a signature before it starts the system, and what's in the apps archive, `App.zip`, which nobody has opened yet ([software](docs/software.md#pioneers-source-release)).
- **Bulletins not yet opened.** The flat-file sweep found Entune 3.0-era bulletins nobody has read. They're listed in [sources](docs/sources.md#the-flat-file-sweep).
- **A second tier's update file.** Its header gives the kernel's size, which can be set beside the four boards' kernels to test the Dione reading ([software](docs/software.md#which-board-is-the-corollas-audio-unit)).
- **A Panasonic Audio-unit update file.** The `DA` files read so far are two navigation files, `17TMT2NA-DA02` and, header only, `17TMT2NA-DA50` ([updates](docs/updates.md#the-navigation-meu-update)). No `17TDT…-DA…` Audio file has been read. Whether one is locked like Pioneer's is the question.
- **The navigation unit's payload.** The scrambling over it is undone. What is under it isn't confirmed, though it may be KIWI map data, and no tool for this file turned up. Reading it would mean writing one ([updates](docs/updates.md#under-the-xor-what-the-data-looks-like)).

## Not coming

- Toyota firmware, update files or code, in here or linked from here.
- A tool that gets past the lock on the Audio unit's update file, or instructions for one ([rights](docs/rights.md)).
- Copies of the chip makers' manuals. The references link to them.
- Anything that needs a VIN.
