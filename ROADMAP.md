# Roadmap

What these notes are for, what's being looked into next, and what isn't coming. The checkpoints reached and next are in [MILESTONES.md](MILESTONES.md). What changed, and when, is in [CHANGELOG.md](CHANGELOG.md). Nothing here has a date. It's a hobby project.

## Aims

- Answer four questions about Toyota's US Entune 3.0 head units. Which one is in a car, and who built it? How does it update, and what's inside the update file? What software runs on it, and on what chip? What do the licences and the law let an owner do?
- A source on every claim, and a plain "not checked" or "not known" where there isn't one.
- Plain words, for someone who has never opened a head unit.

## Being looked into

The questions the notes can't answer yet are in the README's [open questions](README.md#open-questions). The leads after those:

- **The E2's ball map.** The E2's pin table matches the RZ/G1E's row for row, but no E2 ball map or board schematic has turned up. SILK's circuit manual was once on Renesas's site. Dione's console is on `GP3_30` and `GP3_31`, but without a ball map or schematic nobody can say which pads those are ([chips](docs/chips.md#renesass-own-e2-boards)).
- **Bulletins not yet opened.** The flat-file sweep found Entune 3.0-era bulletins nobody has read. They're listed in [sources](docs/sources.md#the-flat-file-sweep).
- **An Audio Plus update file for the 2020 Corolla.** The Premium Audio file, `17TDT2NA-EA02`, gives the same kernel size as the Audio file, so the size test can't tell those two tiers apart, and whether that means one board or a test too blunt for it isn't known ([software](docs/software.md#which-board-is-the-corollas-audio-unit)). An Audio Plus file would show whether the middle tier differs.
- **A Panasonic Audio-unit update file.** The `DA` files read so far are two navigation files, `17TMT2NA-DA02` and, header only, `17TMT2NA-DA50` ([updates](docs/updates.md#the-navigation-meu-update)). No `17TDT…-DA…` Audio file has been read. Whether one is locked like Pioneer's is the question.
- **The navigation unit's payload.** The scrambling over it is undone. What is under it isn't confirmed, though it may be KIWI map data, and no tool for this file turned up. Reading it would mean writing one ([updates](docs/updates.md#under-the-xor-what-the-data-looks-like)).

## Not coming

- Toyota firmware, update files or code, in here or linked from here.
- A tool or key that gets past the lock on the Audio unit's update file, or instructions for one. Nothing here gets past that lock. The navigation file's scramble is described in [updates](docs/updates.md#its-payload-is-a-repeating-key-xor) without its value ([rights](docs/rights.md)).
- Copies of the chip makers' manuals. The references link to them.
- Anything that needs a VIN.
