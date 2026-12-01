# Milestones

Checkpoints in the research and in the notes: the ones reached, and the ones next. Each links to the page that backs it, and says what that page says, hedges included. [ROADMAP.md](ROADMAP.md) is what's being looked into and what isn't coming. [CHANGELOG.md](CHANGELOG.md) is what changed, and when. Nothing here has a date. It's a hobby project.

## Reached

### The information

- **Which unit is which.** The first eight characters of a Model ID give the tier, as the bulletins pair them, with one exception: on the newer `19` units a `1` can also mean Audio with SiriusXM. The file names also point to who built the unit, but that's a pattern seen across the bulletins, not something Toyota states ([what the ID means](docs/identify.md#what-the-id-means), [who built it](docs/identify.md#who-built-it)).
- **Model ID tables.** The 2020 and 2021 Corolla, the Corolla Hatchback, the 2019 RAV4 and other models, from the bulletins opened so far on NHTSA's site. More bulletins exist than were opened ([identify](docs/identify.md#other-models)).
- **How an owner updates one.** The owner portal, the dealer route, the steps in the car and the bulletins' warnings ([updates](docs/updates.md#the-owner-portal)).
- **One real install.** A 2020 Corolla's Audio unit, updated from a USB stick, from 1005 to 1010 ([updates](docs/updates.md#installing-it-on-a-real-unit)).
- **What one unit's own screen lists.** The open source parts on its Software Information screen. It's a partial reading, from a video ([software-information](docs/software-information.md)).
- **What the licences and the law say.** What the open source licences, Toyota's own licence and the US law on digital locks each say an owner can and can't do. It isn't legal advice ([rights](docs/rights.md#at-a-glance), [DISCLAIMER.md](DISCLAIMER.md)).
- **Toyota's end of life.** A search found no official end-of-life notice for the head unit itself. What Toyota retired is the online services ([updates](docs/updates.md#toyotas-sunset-notices)).
- **Every source in one list.** An APA 7 reference list, each entry with the UTC time it was read ([sources](docs/sources.md)).
- **Units seen on real cars, side by side.** A table of units read off real cars' own screens, and one row per unit lining up every identifier ([seen on real cars](docs/identify.md#seen-on-real-cars), [side by side](docs/identify.md#every-identifier-side-by-side)).
- **How sure each claim is.** Four grades, defined once, and a table at the end of each page on the units that grades its parts ([sources](docs/sources.md)).
- **A way in for owners.** Six steps to check your own unit, done parked, a glossary, and what to do when your Model ID isn't in the tables ([check your own unit](docs/check-your-unit.md), [glossary](docs/glossary.md), [identify](docs/identify.md#if-your-model-id-isnt-here)).
- **What was looked for and not found.** The searches that came up empty, so nobody repeats them blind ([README](README.md#looked-for-not-found)).

### The research

- **The Audio update file, part by part.** The header is read byte by byte, and the 2018 Camry file's voice data is plain (the Corolla's file has none). The bootloader, kernel and system look encrypted, and nothing tried opens them ([updates](docs/updates.md#inside-one-update-file)).
- **The navigation update file's outer layer.** A 32-byte repeating XOR, undone in one pass. What's under it isn't identified: it may be KIWI ([the XOR](docs/updates.md#its-payload-is-a-repeating-key-xor), [what's under it](docs/updates.md#under-the-xor-what-the-data-looks-like)).
- **Pioneer's source release, read.** Four boards on Renesas R-Car Gen2 chips, kernel 3.10, a Yocto Project build and no AGL layer. That doesn't rule out AGL code elsewhere in the shipped system. The apps half is libraries, and names no `.kwi` ([software](docs/software.md#pioneers-source-release)).
- **A probable board for the Corolla's Audio unit.** Probably Pioneer's Dione, going by the kernel's size in its update file and by `7794` on the processor in the FCC photos for `AJDK102`, the label on two used units with the car's part number. Those are other units, not the car's, and none of it is proof ([software](docs/software.md#which-board-is-the-corollas-audio-unit)).
- **The chips and which manuals are open.** Which of the Renesas and NXP manuals are open, and what the open ones say ([chips](docs/chips.md#whats-open-and-what-isnt)).
- **A second tier's update file.** The 2020 Corolla's Premium Audio file gives the same kernel size as its Audio file. Whether that means the same board or a test too blunt to tell isn't known ([updates](docs/updates.md#one-more-17t-audio-file), [software](docs/software.md#which-board-is-the-corollas-audio-unit)).
- **What others have done.** A security lab's teardown of a related Lexus unit, and other projects on Toyota firmware, Pioneer's aftermarket units and other brands' head units ([software](docs/software.md#inside-a-related-unit), [related](docs/related.md)).

## Next

### The research

- **Confirm or rule out Dione**, with a boot log or a chip marking on the car's own unit ([software](docs/software.md#which-board-is-the-corollas-audio-unit)).
- **Settle the Audio unit's system image.** Is it encrypted, and is it signed? Every test points to encryption, but that isn't proof ([updates](docs/updates.md#inside-one-update-file)).
- **Identify what's under the navigation file's XOR** ([updates](docs/updates.md#under-the-xor-what-the-data-looks-like)).
- **Find the source for the Panasonic and Denso-Ten units**, if it's public ([software](docs/software.md#open-source-notices)).

### The information

- **Open the bulletins the sweep found.** Some Entune 3.0-era bulletins weren't read ([sources](docs/sources.md#the-flat-file-sweep)).
- **Fill in the Software Information list.** A part's name, the English heading and the licence text past its opening lines are still missing. The licences of four parts are in the source release, though not read off the screen ([software-information](docs/software-information.md#filling-in-the-gaps)).
