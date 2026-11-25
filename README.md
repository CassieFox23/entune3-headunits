# entune3-headunits

Notes on Toyota's Entune 3.0 head units in the US (about 2018 to 2021): how to tell which one you have, how they get updated, and what runs inside.

## What this is for

It started with a simple question about a 2020 Corolla: can you get the head unit's software and update it yourself, and what is it running? The answers turned out to be spread across about a dozen Toyota service bulletins on NHTSA's site, Toyota's own pages, a Linux Foundation press release, Wikipedia and a few GitHub projects. This puts them in one place, with a source on every claim.

It's notes, not tools. There's no firmware or Toyota software in here.

## The short version

- **Every unit shows a Model ID.** Menu → Setup → General → Software Update. The first eight characters give the tier: `17TDT0NA` is Audio, `17TDT1NA` Audio Plus, `17TDT2NA` Premium Audio. See [identify](docs/identify.md).
- **All three 2020 Corolla tiers are in Toyota's Pioneer bulletin**, so they're most likely all Pioneer-built. Wikipedia's "Audio Plus and Premium are Panasonic" matches the Camry's bulletins, not the Corolla's.
- **Owners can get updates free, one at a time.** [toyota.com/firmware-updates](https://www.toyota.com/firmware-updates) takes a VIN and gives the update file for that car, if there is one. That file carries the bootloader, kernel and system, but that half looks encrypted; the voice data in it is plain. One file it gave for a 2020 Corolla's VIN carried a 2018 Camry's Model ID. Picking the Model ID on a second try gave the right one, so check yours before installing. See [updates](docs/updates.md).
- **A car with navigation has a second update file, and its lock is weak.** The navigation unit (MEU) ships its map data in its own `.kwi`. The payload is wrapped in a 32-byte repeating-key XOR — not real encryption — which came apart here in one pass, key and all. Under it sits a proprietary Denso/Aisin **KIWI** map container that no public tool can read, so the map data stays packed. The Audio unit's system image shows none of this weakness and is still locked. See [updates](docs/updates.md#the-navigation-meu-update).
- **It's meant to be Linux.** Toyota and the Linux Foundation said in 2017 that this generation runs [Automotive Grade Linux](https://www.automotivelinux.org/) (AGL). Wikipedia says Entune before it ran QNX. But one Pioneer-built Camry unit studied on GitHub runs Android 7.1.2. See [software](docs/software.md).
- **Pioneer publishes source for the open source parts.** The unit's own Software Information screen gives the address. The platform archive there is a Yocto Project Linux, kernel 3.10, for four boards with dual-core Renesas chips and 1 to 2 GB of memory. No AGL layer is in its build, and its kernel has Android's drivers switched on. The Corolla's Audio unit is probably its smallest board, Dione. See [software](docs/software.md#pioneers-source-release).
- **Nobody has cracked an Entune 3.0 unit open in public**, as far as a search could find. The closest is a security lab's 2020 teardown and root of a 2017 Lexus unit, which names the two parts Toyota's bulletins call DCU and MEU. See [software](docs/software.md#inside-a-related-unit) and [related](docs/related.md).
- **Pioneer's FCC filings are public**, photos of the circuit board included. A Corolla owner's manual names two of them, `AJDK101` and `AJDK102`. The labels on two used Audio units with the Corolla's part number read `AJDK102`, and that filing's processor lid reads `7794`, the number in the name of the E2 chip Dione uses. See [identify](docs/identify.md#which-one-the-audio-unit-is).
- **Toyota has moved on from it.** Its next multimedia system was announced in 2021, to debut late that year, though the announcement doesn't name Entune. A search on 25 Nov 2026 found no official end-of-life notice for the head unit itself, only for its online services. Toyota Canada lists the 2020 Corolla among the cars that lost App Suite when its services were discontinued in October 2023, and Scout GPS Link when its support ended on 30 October 2023; its tables cover Canadian models. Toyota's US notice, *Toyota App Suite Sunset*, says App Suite services would stop "on or around October 30, 2023" and lists the Corolla from 2012 to 2023. Its Scout GPS Link list names only select 2016 to 2018 models, so in the US the 2020 Corolla isn't on it. Toyota's US terms list the cars that lost features when Verizon's 3G network closed in 2022, and no Corolla is on that list. On 24 Nov 2026 the newest file the owner portal had for the Corolla's Audio unit was one released on 31 August 2021, so the October 2023 update the US notice mentions, to remove the App Suite icons "for certain models and model years", wasn't on the portal for it then. See [updates](docs/updates.md#the-corollas-own-file) and [sources](docs/sources.md#toyota-pages).

## What's in here

| Path | What it is |
|---|---|
| [`docs/identify.md`](docs/identify.md) | Reading the Model ID, the Model ID tables for the Corolla and fourteen other models, and Pioneer's FCC IDs |
| [`docs/updates.md`](docs/updates.md) | The owner portal, the dealer route, the steps in the car, the warnings, what's inside the Audio and navigation update files, and one real install |
| [`docs/software.md`](docs/software.md) | AGL, the Android exception, a teardown of a related Lexus unit, open source notices, and Pioneer's source release |
| [`docs/software-information.md`](docs/software-information.md) | The open source parts one unit's own Software Information screen lists, as far as a video of it could be read |
| [`docs/chips.md`](docs/chips.md) | The Renesas and NXP chips, which of their manuals are open, and what the open ones say, with two diagrams |
| [`docs/related.md`](docs/related.md) | Other projects: Toyota, other brands, and wireless CarPlay dongles |
| [`docs/rights.md`](docs/rights.md) | What the open source licences, Toyota's own licence and the US law on digital locks each say you can and can't do |
| [`docs/diagrams.md`](docs/diagrams.md) | Five diagrams of what's known so far: inside the unit, the update path, two update files, a timeline, and a map of the research |
| [`docs/sources.md`](docs/sources.md) | Every bulletin and page used, as an APA 7 reference list |
| [`DISCLAIMER.md`](DISCLAIMER.md) | Not affiliated, not legal advice, your car your risk, and what's in here and what isn't |
| [`CONTRIBUTING.md`](CONTRIBUTING.md), [`AI_POLICY.md`](AI_POLICY.md), [`SECURITY.md`](SECURITY.md) | How to help, how AI is used here, and where privacy or security problems go |
| [`ROADMAP.md`](ROADMAP.md), [`CHANGELOG.md`](CHANGELOG.md) | What's being looked into next, and what changed when |

## Open questions

- How much of AGL is in the shipped system? Pioneer's published platform build is plain Yocto Project Linux with no AGL layer ([software](docs/software.md#pioneers-source-release)). Its kernel is set up for SELinux, where AGL used Smack ([software](docs/software.md#what-the-kernel-is-set-up-for)). And one Camry unit studied elsewhere runs Android.
- Is the Audio unit's system image really encrypted, and is it signed? Every test points to encryption and none breaks it, but that isn't proof; the 256-byte block in front of the payload is signature-sized but unidentified, and the voice-data half is plain ([updates](docs/updates.md#inside-one-update-file)).
- Is the Corolla's Audio unit really Pioneer's Dione board? The kernel's size in its update file points there, and so does the `7794` on the processor in its FCC filing's photos. A boot log or a chip marking on the car's own unit would settle it ([software](docs/software.md#which-board-is-the-corollas-audio-unit)).
- What unpacks a `.kwi`? Nothing in the platform half of Pioneer's source release mentions one, and the apps half wasn't opened ([software](docs/software.md#quick-boot-what-snapshot-is)).
- Can the navigation unit's KIWI map data be read? The XOR over it is broken, but the KIWI container underneath has no public reader; getting at the maps would mean writing a custom parser ([updates](docs/updates.md#under-the-xor-a-proprietary-kiwi-container)).
- Where is the source for the Panasonic and Denso-Ten units? Pioneer's is linked from the unit's own screen ([software](docs/software.md#open-source-notices)).
- The Corolla's Audio unit is `AJDK102` by two used units' labels ([identify](docs/identify.md#which-one-the-audio-unit-is)). Its filing covers Wi-Fi, and the real unit has a Wi-Fi option in Setup. Which tier is `AJDK101`?
- Which 2020 Corolla trims got which tier? One 2020 Corolla had Audio ([identify](docs/identify.md#seen-on-a-real-unit)); 2021's trims are in [identify](docs/identify.md#2021-corolla) too.
- Are the slides or a video from the 2019 "Tuning Entune" talk online?

## Toyota

I'm not affiliated with Toyota at all. Nobody there asked for this, helped with it or looked it over.

Toyota and Entune are Toyota's trademarks. The names are only here because that's what this is about.

There's no Toyota firmware or code in this repo. What's quoted from the bulletins is file names, menu paths and short warnings, each linked back to the bulletin on NHTSA's site. From the update files read here, only part names, version strings, release notes and a few file names are quoted. No update file is in here. From one unit's Software Information screen, what's listed is the names, versions and licences of its open source parts.

## Help

Got a question, spotted something wrong, or have a Model ID that isn't in the tables? Post it in [Discussions](https://github.com/CassieFox23/entune3-headunits/discussions), where each kind of post has its own short form. Leave the VIN out: it isn't needed and it identifies the car.

Issues and pull requests are turned off. Every change to the notes is written by the maintainer, from what's posted and its source. [CONTRIBUTING.md](CONTRIBUTING.md) says what helps most.

## License

The write-up is [GPL-3.0](https://www.gnu.org/licenses/gpl-3.0.html). See [`LICENSE`](LICENSE). Holder: Cassie_Fox.
