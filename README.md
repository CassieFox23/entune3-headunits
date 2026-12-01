<p align="center"><img src="docs/wordmark.png" alt="entune3-headunits" width="600"></p>

Notes on **Toyota's Entune 3.0** head units in US cars from about 2018 to 2022: how to tell which one you have, how it gets updated, what runs inside, and what the licences and the law let an owner do with it. It started with one question about a 2020 Corolla.

New to this? Walk the six steps in [check your own unit](docs/check-your-unit.md), done parked, or start with [identify](docs/identify.md) to find out which unit you have. Words like Model ID, `.kwi`, Dione and R-Car E2 are explained in the [glossary](docs/glossary.md).

![Boxes for the bootloader, kernel, system and apps of an Entune 3.0 Audio unit, with the three chips its drivers point at, coloured by where each fact comes from](docs/diagrams/inside-the-unit.png)

<sub>Drawn with [archify](https://github.com/tt-a1i/archify) (MIT). Each diagram has an explorable version on the [diagrams](docs/diagrams.md) page.</sub>

**What's in**: Model ID tables for the Corolla and fourteen other models, the update path, what's inside three update files and the headers of seven more, Pioneer's source release, the chips, and what the licences and the law say. What's still open is under [open questions](#open-questions) and in the [roadmap](ROADMAP.md).

The short of it: you can update the unit yourself for free, but you can't read most of what you install. The system half of the update file looks encrypted, and as far as a search found, nobody has rooted one of these units or dumped its software in public.

**Read off a car by its owner so far:** one unit, the Audio unit in a 2020 Corolla. Its screens gave Model ID `17TDT0NA-EA12`, Parts No. `86140-12350`, and software `1005`, then `1010` after an update, on 24 Nov 2026 ([identify](docs/identify.md#seen-on-a-real-unit)). What's true of that unit may not be true of yours.

## What it found (short version)

- **Every unit shows a Model ID.** Menu → Setup → General → Software Update. The first eight characters give the tier: `17TDT0NA` is Audio, `17TDT1NA` Audio Plus, `17TDT2NA` Premium Audio. On the newer `19` units a `1` can also mean Audio with SiriusXM. All three 2020 Corolla tiers are in Toyota's Pioneer bulletin. See [identify](docs/identify.md).

- **Owners can get updates free.** [toyota.com/firmware-updates](https://www.toyota.com/firmware-updates) takes a VIN and gives that car's update file, if there is one. Check the Model ID in it before installing: one lookup for a Corolla gave a 2018 Camry's file. See [updates](docs/updates.md).

![A path from reading the Model ID in the car, to Toyota's owner portal, to a file on a USB stick, and back to the car for the install](docs/diagrams/update-workflow.png)

- **The update file is only half readable.** Its header is plain, and so is the voice data in the files that have it: the 2018 Camry's file does, the Corolla's doesn't. The bootloader, kernel and system look encrypted, and nothing tried here opens them. See [inside one update file](docs/updates.md#inside-one-update-file).

![A tree of two update files, each split into a plain header with its parts table and an unreadable system section, and one with a readable voice data section](docs/diagrams/kwi-files.png)

- **The navigation file's lock is weak.** It's a 32-byte repeating XOR, not real encryption, and it came apart in one pass. Under it sits a packed container that isn't identified (it may be KIWI map data), and no tool for it turned up. See [the navigation update](docs/updates.md#the-navigation-meu-update).

- **It runs Linux, just maybe not the one Toyota announced.** Toyota and the Linux Foundation said in 2017 that this generation runs Automotive Grade Linux (AGL). Pioneer's published source is plain Yocto Project Linux with kernel 3.10 and no AGL layer, and one Pioneer-built Camry unit studied on GitHub runs Android. See [software](docs/software.md).

- **The Corolla's Audio unit is probably Pioneer's Dione board, on a Renesas R-Car E2 chip.** The kernel's size in its update file and the `7794` on the processor in its FCC photos both point there. See [identify](docs/identify.md#which-one-the-audio-unit-is) and [chips](docs/chips.md).

- **Nobody has rooted one or dumped its software in public**, as far as a search found. The closest is a security lab's 2020 teardown of a related Lexus unit. See [related](docs/related.md).

- **Toyota has moved on.** Its online apps (App Suite) were switched off around 30 October 2023, and the 2020 Corolla is on Toyota's list. On 24 Nov 2026 the newest update the portal had for the Corolla's Audio unit was from 31 August 2021. No end-of-life notice for the head unit itself turned up. See [Toyota's sunset notices](docs/updates.md#toyotas-sunset-notices).

![A timeline in four rows, Pioneer, Toyota, others and this unit, running from 2017 to 2026](docs/diagrams/entune3-timeline.png)

Every claim in the docs links to its source in [sources](docs/sources.md), an APA 7 reference list.

## What this is for

It started with a simple question about a 2020 Corolla: can you update the head unit yourself, and what is it running? The answers were spread across about a dozen Toyota service bulletins on NHTSA's site, Toyota's own pages, a Linux Foundation press release, Wikipedia and a few GitHub projects. This puts them in one place:

- Which Entune 3.0 unit is in a car, and who built it?
- How does it get updated, and what's inside the update file?
- What software runs on it, and on what chip?
- What do the licences and the law let an owner do with it?

It's notes, not tools. There's no firmware or Toyota code in here.

## What's in here

| Path | What it is |
|---|---|
| [`docs/check-your-unit.md`](docs/check-your-unit.md) | Six things you can check on your own car, in order, each linked to the page with the detail |
| [`docs/identify.md`](docs/identify.md) | Reading the Model ID, which 2020 Corolla trim got which tier, the Model ID tables for the Corolla and fourteen other models, the units seen on real cars, and Pioneer's FCC IDs |
| [`docs/updates.md`](docs/updates.md) | The owner portal, the dealer route, the steps in the car, the warnings, what's inside the Audio and navigation update files, one real install, and Toyota's sunset notices |
| [`docs/software.md`](docs/software.md) | AGL, the Android exception, a teardown of a related Lexus unit, open source notices, and Pioneer's source release |
| [`docs/software-information.md`](docs/software-information.md) | The open source parts one unit's own Software Information screen lists, as far as a video of it could be read |
| [`docs/chips.md`](docs/chips.md) | The Renesas and NXP chips, which of their manuals are open, and what the open ones say, with two diagrams |
| [`docs/related.md`](docs/related.md) | Other projects: Toyota, other brands, and wireless CarPlay dongles |
| [`docs/rights.md`](docs/rights.md) | What the open source licences, Toyota's own licence and the US law on digital locks each say you can and can't do |
| [`docs/diagrams.md`](docs/diagrams.md) | Six diagrams of what's known so far: inside the unit, the update path, two update files, a timeline, a map of the research, and where an owner starts |
| [`docs/glossary.md`](docs/glossary.md) | The terms the notes lean on, in plain words, each linked to the page that explains it |
| [`docs/sources.md`](docs/sources.md) | Every bulletin and page used, as an APA 7 reference list, and the four grades for how sure a claim is |
| [`DISCLAIMER.md`](DISCLAIMER.md) | Not affiliated, not legal advice, your car your risk, and what's in here and what isn't |
| [`LEGAL.md`](LEGAL.md) | The licences on this repo's own files, the head unit's open source parts and the projects the notes link to, and the trademarks they name |
| [`CONTRIBUTING.md`](CONTRIBUTING.md), [`AI_POLICY.md`](AI_POLICY.md), [`SECURITY.md`](SECURITY.md) | How to help, how AI is used here, and where privacy or security problems go |
| [`ROADMAP.md`](ROADMAP.md), [`MILESTONES.md`](MILESTONES.md), [`CHANGELOG.md`](CHANGELOG.md) | What's being looked into next, the checkpoints reached and next, and what changed when |

## Open questions

- How much of AGL is in the shipped system? Pioneer's build has no AGL layer, and its kernel is set up for SELinux where AGL used Smack ([software](docs/software.md#pioneers-source-release)).
- Is the Audio unit's system image really encrypted, and is it signed? Every test points to encryption, but that isn't proof ([updates](docs/updates.md#inside-one-update-file)). The U-Boot source in Pioneer's release checks CRCs and has no signature code, though that's not necessarily what the shipped unit runs ([software](docs/software.md#where-the-parts-live)).
- Is the Corolla's Audio unit really Dione? A boot log or a chip marking on a real unit would settle it ([software](docs/software.md#which-board-is-the-corollas-audio-unit)).
- What unpacks a `.kwi`? Neither half of Pioneer's source release names one. The apps half is libraries, with a few Pioneer-side additions and no separate application ([software](docs/software.md#quick-boot-what-snapshot-is)).
- What is in the navigation unit's payload, and can it be read? It may be KIWI map data, but that isn't confirmed, and reading it would take a custom parser ([updates](docs/updates.md#under-the-xor-what-the-data-looks-like)).
- Where's the source for the Panasonic and Denso-Ten units? Pioneer's is linked from the unit's own screen. Denso-Ten publishes source per product, and the packs opened there (a Linux 3.10 one, a 2.6.35 one, and licence lists naming a 3.10 kernel) haven't been tied to a Toyota unit. DENSO's own Toyota page, in the entries opened, offers source for older Intel systems and a 2022 set with a hypervisor and Yocto-style Linux, and only licence lists for its displays ([software](docs/software.md#open-source-notices)).
- Which tier is FCC ID `AJDK101`? The Corolla's Audio unit is probably `AJDK102`, going by two used units' labels ([identify](docs/identify.md#which-one-the-audio-unit-is)).
- Are the slides or a video from the 2019 "Tuning Entune" talk online ([related](docs/related.md))?

## Looked for, not found

Dead ends, so nobody has to walk them twice. Each one links to the page that tells it, and gives the day of the search where that page does.

- **A public project that opens one of these units.** A GitHub search and a few web searches on 24 and 25 Nov 2026 found none that roots an Entune 3.0 unit or dumps its firmware ([related](docs/related.md)).
- **Slides or a video of the 2019 "Tuning Entune" talk.** Neither its listing nor the conference's schedule page links any, and two searches found none ([related](docs/related.md#toyota-head-units)). It's still among the [open questions](#open-questions).
- **A public download of Toyota's source for these units.** A web search on 24 Nov 2026 turned up none. The unit's own screen turned out to be the way in for Pioneer's, and for the other makers' units it's still open ([software](docs/software.md#open-source-notices)).
- **The full report Keen Security Lab said would follow in 2021,** on a related Lexus unit. A search on 25 Nov 2026 found none ([software](docs/software.md#inside-a-related-unit)).
- **The car's printed owner's manual, OM12L73U, online.** A search on 24 Nov 2026 didn't find it ([identify](docs/identify.md#fcc-ids)).
- **Renesas's manuals for the R-Car M2-N and M2-W.** Two guessed addresses answered 404, and two web searches found none ([chips](docs/chips.md#whats-open-and-what-isnt)).
- **A schematic or a ball map for Renesas's own E2 boards.** The old links answer 404 and the Internet Archive has no copy of the files ([chips](docs/chips.md#renesass-own-e2-boards)).
- **A place to report a security flaw to Denso or Denso-Ten.** None found on 25 Nov 2026 ([SECURITY.md](SECURITY.md)).

Found, but shut:

- **TIS, Toyota's service site.** Only its login page was reached ([sources](docs/sources.md#toyota-pages)).
- **Toyota Europe's bulletins on the Touch 2 units.** By a forum's guide they're on Toyota-Tech.eu, behind an account and a subscription, and they weren't read ([related](docs/related.md#toyota-head-units)).
- **Renesas's common manual for its second-generation R-Car chips.** A guessed address leads to a myRenesas login, and which document sits behind it isn't confirmed ([chips](docs/chips.md#whats-open-and-what-isnt)).

## Toyota

I'm not affiliated with Toyota at all. Nobody there asked for this, helped with it or looked it over.

Toyota is a trademark of Toyota Motor Corporation, and Entune is the name Toyota gave these systems. The names are only here because that's what this is about. [LEGAL.md](LEGAL.md#trademarks) lists the trademarks the notes name.

There's no Toyota firmware or code in this repo. What's quoted from the bulletins is file names, menu paths and short warnings, each linked back to the bulletin on NHTSA's site. From the update files read here, [updates](docs/updates.md) prints their readable header fields, a few file and voice names, one certificate's subject, SHA-256 hashes for nine of the ten files, and measurements of the parts that can't be read. Of the unreadable or scrambled contents, it prints only the first two bytes of one payload. No update file is in here. From one unit's Software Information screen, what's listed is the names, versions and licences of its open source parts.

## Help

Got a question, spotted something wrong, or have a Model ID off your own car's screen, whether or not it's in the tables? Post it in [Discussions](https://github.com/CassieFox23/entune3-headunits/discussions), where each kind of post has its own short form. Leave the VIN out: it isn't needed and it identifies the car.

Issues and pull requests are turned off. The notes are written with AI: Claude, Anthropic's model, writes each change for the maintainer, who owns it, from what's posted and its source ([AI_POLICY.md](AI_POLICY.md)). [CONTRIBUTING.md](CONTRIBUTING.md) says what helps most.

## License

The write-up is [GPL-3.0](https://www.gnu.org/licenses/gpl-3.0.html). See [`LICENSE`](LICENSE). Holder: Cassie_Fox. The diagrams were made with [archify](https://github.com/tt-a1i/archify) (MIT), and their HTML versions carry its viewer code and an embedded font under the [SIL Open Font License](https://openfontlicense.org).
