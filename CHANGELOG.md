# Changelog

Format after [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). These are notes, so there are no releases: entries go by day, in UTC. Each commit's message says what changed and why.

## 2026-11-25

### Added

- The notes: how to read a unit's Model ID and which tier it is, the Model ID tables from Toyota's bulletins for the 2020 and 2021 Corolla and fourteen other models, the owner portal and the dealer route for updates, the steps in the car and the bulletins' warnings.
- One real unit: a 2020 Corolla's Audio unit (`17TDT0NA-EA12`, part `86140-12350`), its screens, and its update from version 1005 to 1010.
- Inside the update files: the `.kwi` header byte by byte, a system part that looks encrypted next to plain voice data, and the navigation unit's file, whose 32-byte repeating XOR is undone, with a packed container under it that may be KIWI map data (not confirmed).
- What runs inside: AGL and its licences, the Android exception, Keen Lab's teardown of a related Lexus unit, the unit's own open source list read from a video, and Pioneer's source release (a Yocto Project Linux with kernel 3.10 for four boards on Renesas R-Car Gen2 chips; the Corolla's Audio unit is probably Dione).
- Related projects: other Toyota and other-brand work, aftermarket Pioneer firmware and its tools, and wireless CarPlay dongles.
- `docs/rights.md`: the open source licences, Toyota's vehicle software licence and the US law on digital locks, quoted side by side.
- `docs/chips.md`: the Renesas and NXP chips, which of their manuals are open, and what the open ones say.
- Seven diagrams, each as a picture with an explorable HTML file beside it.
- `docs/sources.md`: every source as an APA 7 reference.
- The Corolla Audio unit's FCC ID: `AJDK102`, going by the labels on two used `86140-12350` units. The FCC test reports and board photos: no radio module named, and processor lids reading `7794`, which fits the E2's R8A7794.
- The real unit's Setup has a Wi-Fi option, which fits `AJDK102`'s Wi-Fi band.
- Which 2020 Corolla sedan trim got which tier, from Toyota's November 2018 launch press release, in `docs/identify.md`. The README's open question on it is gone.
- `docs/chips.md`: Renesas's own E2 boards, Alt and SILK, beside Pioneer's Dione files (console, flash, eMMC, SD, Ethernet, memory, audio). The E2's and the RZ/G1E's pin tables, row by row: the same 340 pins in the same order, with the E2-only functions blanked on the RZ/G1E. SILK's boot-mode table from an early hardware manual. No schematic found.
- `LEGAL.md`: the licences on the repo's own files (with archify's MIT notice for the viewer inside the diagrams), the head unit's open source parts by licence, the linked projects' licences, and the trademarks the notes name.
- `DISCLAIMER.md`, and the repo's own rules: `AGENTS.md`, `CONTRIBUTING.md`, `AI_POLICY.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`, `ROADMAP.md` and this changelog. Feedback moves to Discussions, with a form for each category.
- `MILESTONES.md`: the checkpoints the research has reached and the ones next, each linking to the page that backs it. The README's page table and `AGENTS.md`'s layout row name it, and the ROADMAP points to it.
- `docs/related.md`: Toyota's Global Infotainment System Portal, a different head unit family from Entune 3.0 (a Display Audio developed by Faurecia Clarion Electronics, with a Telechips-named Linux 3.18 source zip), with seven entries in `docs/sources.md`. Which cars carry it isn't known.
- `LEGAL.md`'s trademark list names the companies in the portal note (Suzuki, Clarion, Faurecia, Telechips, Toyota Kirloskar Motor, Toyota Tsusho) and says who owns which marks wasn't checked.
- `docs/sources.md`: two Toyota navigation manuals (OM0E140U and OM62086U) and five pages from denso-ten.com, each with its read time and SHA-256.
- `docs/software.md`: what two Toyota navigation manuals point at (DENSO's `ivi/toyota` page, which can't be read here) and Denso-Ten's per-product source pages, including a Linux 3.10 LTSI pack that nothing read ties to Toyota. The README's Panasonic and Denso-Ten question says so.
- `docs/related.md`: Toyota Touch 2, the European head unit line (Harman's part in it, the three tiers, three Harman declarations for Toyota), and Android Auto added after sale in the UK and Australia, with nine entries in `docs/sources.md`. Who builds a 2019 European Corolla's unit, and why US 2020 cars got no such update, weren't found.
- `docs/updates.md`: "Other update files read", the headers of seven more `.kwi` files: a second navigation file, two newer Audio files and three older Denso-Ten-pattern files. The README and ROADMAP counts say so.
- `docs/related.md`: who builds Europe's Toyota Touch 2, secondhand. A German owners' forum's list of Toyota Motor Europe bulletins names Panasonic for the main unit and Harman beside it, and has the retrofit bulletin that added Apple CarPlay and Android Auto. The bulletins themselves weren't read. Three entries in `docs/sources.md`.
- `docs/sources.md`: eight entries for DENSO's Toyota open source site: three pages read through pastes, the two Navigation source archives and the three Display licence files, each with its read time and SHA-256.
- `docs/software.md`: what DENSO's `ivi/toyota` page offers. Its Navigation source is an Intel MeeGo system with a 2.6.37.6 kernel, its Display entries are T-Kernel licence lists with no source, and nothing read is a Linux 3.x, Yocto or AGL release for the Entune 3.0 years.
- `docs/sources.md`: three more DENSO-related archives saved by hand (the 2016 Navigation-named source pack and the CCU 2022 source and licence files), with SHA-256s and read times. Their page entries weren't stated.
- `docs/software.md`: three more DENSO archives. A Linux 3.8.0 Intel Bay Trail pack that names DENSO tickets, and a 2022 set with QNX hypervisor patches and Yocto-style Linux names on Intel x86-64. Neither is Renesas R-Car or AGL, and the 2022 set is later than the Entune 3.0 years.
- `docs/sources.md`: the Prius Prime and Prius Navigation licence list `license_to16003_00.txt`, with its read time and SHA-256.
- `docs/software.md`: the Prius Prime and Prius Navigation licence list, the one DENSO list that names Entune (an `Entune_Service` label with SmartDeviceLink). It describes the same Intel Bay Trail platform as the 2016 pack, not the Renesas units.
- `docs/sources.md` and `docs/software.md`: DENSO's Prius Prime and Prius Navigation page, read through a paste. It has a 2019-or-later and a 2016-18 entry, each with licence and source links, and the 2019-or-later source link answers 404.
- `docs/software.md` and `docs/sources.md`: the Prius page's 2016-18 licence list, compared with the 2019-or-later one. The same Intel platform, but only the later list has `Entune_Service` and SmartDeviceLink.
- `docs/software.md`, `docs/sources.md`, `README.md` and `MILESTONES.md`: Pioneer's apps archives, `App.zip` and `App_v2.zip`, opened. They hold stock libraries (Qt 5.4.2's build environment is most of the bytes), with no `.kwi` and no Pioneer application code. Five library folders still hold git `FETCH_HEAD` files that list 1,264 branch names from Pioneer's internal `17Model/17Cy` project, among them `Toyota_DiagCross_Check` and `L2_Stable_Lexus_Touchpanel`.
- `docs/software.md`, `docs/sources.md`, `README.md` and `ROADMAP.md`: Pioneer's U-Boot boot path read for a signature check. Its 2013.01.01 source has no signed-image code. The boot record has a CRC-32, and `bootm` checks the kernel image's header CRC and, unless a `verify` setting says otherwise, its data CRC. What the shipped unit does isn't shown.
- `docs/software-information.md`, `docs/sources.md` and `MILESTONES.md`: the four parts whose licences the screen reading missed (simple-mtpfs, iptables, soxr and libsoup), looked up in Pioneer's source release. They're GPL v2, GPL v2, LGPL v2.1 and the Library GPL v2 by the release's own files, labelled as the release's, not the screen's.
- `docs/chips.md`, `docs/sources.md` and `ROADMAP.md`: Dione's console pins, decoded from its U-Boot's raw pin-controller writes with the kernel's E2 pin tables in Pioneer's release. They are `GP3_30` and `GP3_31`, set as `SCIF0_RXD_C` and `SCIF0_TXD_C`, and the E2 manual's pin list and option table agree. Which pads those reach on a board is still unknown.
- `docs/software.md` and `docs/sources.md`: DENSO's `ivi/tmot` page (Toyota Multi Operation Touch, with a Highlander entry) and the `tm/toyota` licence file (QNX OS for Safety, NVIDIA DRIVE OS and INTEGRITY, no Linux), both read through pastes. A `grep` count finds no QNX in the five saved `ivi/toyota` licence lists (Display and Prius), though the Highlander manual prints a QNX line on its 12.3-inch screen, so the Display entry doesn't plainly cover that screen.
- `docs/software.md` and `docs/sources.md`: Denso-Ten's `14f` and `gi3` source pages opened. `14f` is a Linux 2.6.35.7 pack on Renesas `mach-shmobile` boards; `gi3` lists a 3.10 kernel with a 2014-style userland. Neither names Toyota, Lexus or Entune. The `17CY` label on the `oem/17` pack is also Pioneer's own 2017 project name, so it reads as a year label, not a maker's.

### Changed

- The chip-manuals diagram leaves out the manuals behind a login.
- The README is lighter: two or three sentences per finding, four of the diagrams between them, and a one-line version of each open question. The end-of-life detail moved to a new section in `docs/updates.md`, "Toyota's sunset notices".
- `docs/sources.md` gives each source the UTC time it was read, taken from the research sessions' logs, and writes document dates one way.
- The navigation file's XOR value is left out, here and in the history. The method that finds it stays in `docs/updates.md`.
- The README and `CONTRIBUTING.md` said the maintainer writes every change. They now say what `AI_POLICY.md` says: Claude writes each change for the maintainer, who owns it.
- `docs/updates.md` and `docs/related.md` use no em dashes, like the other pages, and the navigation section's tone is plainer: no "worthless", no scare quotes around "encryption".
- `LEGAL.md` links more of what it names: the repo page behind each row, the licence texts, and each project's own licence file. The trademark list is as it was.
- `docs/sources.md` opens like a reference list: a short lead that links each section, then its conventions as a list. The notes that are only about bulletins moved under Bulletins. Nothing was dropped.
- `LEGAL.md`'s trademark list no longer leaves the portal note's names unchecked. Suzuki, Clarion, Faurecia and Telechips each have a line with the owner the US trademark register lists, Kirloskar has its owner's own statement, and the page says no register was searched for the full names Toyota Kirloskar Motor and Toyota Tsusho. Eight entries in `docs/sources.md`.
- `LEGAL.md`: the words "Toyota Tsusho" are now searched, in TMview. Marks holding them have more than one owner, Toyota Motor Corporation among them, and the line says so. Toyota Kirloskar Motor's name is still unsearched. Two entries in `docs/sources.md`.
- `LEGAL.md`: Toyota Kirloskar Motor's name is searched too, in TMview, which shows three Indian registrations in the company's own name. All six names from the portal note are now checked. One entry in `docs/sources.md`.
- `LEGAL.md`'s whole trademark list is checked. Nineteen marks have a live US registration. Android Auto and Automotive Grade Linux rest on their owners' own lists. The one record read for each of Entune, R-Car and i.MX is dead, and nothing was read for RZ/G, and the page now says so. `docs/sources.md` has a Trademark records section with one table of 28 register records; the six records listed earlier moved into it.
- `LEGAL.md`: Entune is searched in TMview. Toyota's US registration is cancelled, one in Australia is live, and other owners hold the word elsewhere. The TMview searches moved into the Trademark records section of `docs/sources.md`, as one reference with a line per search.
- `LEGAL.md`: R-Car is searched in TMview. Renesas holds it at the EU office and in the UK, India and China, so the line calls it a Renesas trademark again and keeps the cancelled US record. RZ/G is still unsearched.

### Fixed

- The 2024 copyright rule does use the word "entertainment" once, in a trade group's name.
- The board photos' chip markings: an earlier note said they couldn't be read. Close-ups inside the exhibits show the processor lids.
- The research map asked whether the Audio unit is `AJDK101` or `AJDK102`, and listed the trims question as open. Both were answered; the node now asks which tier `AJDK101` is.
- The README's trademark line said more than `LEGAL.md` does about Entune; it now matches.
- The README no longer leans on Wikipedia for Entune being phased out: the 2021 announcement Wikipedia cites doesn't name Entune. It now says no official end-of-life notice for the head unit turned up, only Toyota Canada's notices for App Suite (October 2023) and Scout GPS Link (30 October 2023), both listing the 2020 Corolla. Toyota's US App Suite notice, read in a browser since it loads only by script, lists the Corolla from 2012 to 2023, and its Scout GPS Link list leaves out the 2020 Corolla.
- The PulseAudio link in `docs/software-information.md` answered 404. It now points at the project's page on freedesktop.org.
- Two stale counts: the README said two update files were read and `docs/updates.md` opened with one. Three are read: two Audio files and one navigation file.
- The navigation section of `docs/updates.md` named its payload as the Denso/Aisin KIWI format with no public reader, and said a forum thread had found these map updates can't be cracked. None of that was sourced, and the thread is about another system, the Toyota Touch & Go 2. It now says the payload may be KIWI, that nothing read ties it to that format, and that KIWI tools are listed on club-lexus.ru but weren't tried.
- `ROADMAP.md` said three questions where the README lists four, and one lead asked which serial port Dione's console uses, which the first lead and `docs/chips.md` already answer (SCIF0). It now lists the README's four questions, and that lead asks only about the signature check and the apps archive.
- `ROADMAP.md` said no Panasonic update file had been read, but the navigation file `17TMT2NA-DA02` is a `DA` file and was read. The lead now asks about a Panasonic Audio-unit file, which none of the three read files is.
- The README's opening line named three topics where the list under "What this is for" has four. It now names the fourth, the licences and the law.
- The `docs/software.md` note on the two Toyota manuals and the Denso-Ten pack said the DENSO pages were "not read" when they were never requested, named parts the manuals only point at, and took the `ften` name as general knowledge. It now says what was and wasn't requested, uses the manuals' own words, cites the Fujitsu Ten copyright lines in the kernel files, and reports a search of all 95 entries: the only car-maker trace that is not stock is a `Nissan0601` library path.
- The `docs/software.md` note on DENSO's `ivi/toyota` page said nothing in the Navigation archives names a maker. They name DENSO ("Support Denso 3S board", "Copyright (c) 2013, Denso Corporation") and no Toyota, Lexus or Entune text turned up in the specs, patches and small source files. The "87 BSD-style notices" now say what 87 counts, the README line says "in the entries opened", and the sentence about unwritten pages is gone.
- The 2016-named DENSO pack's address is now recorded: it came from the `navi_2016model_us` folder, which a search summary ties to the Prius Prime and Prius Navigation page. A second zip there, `sourcecode_to16003_00.zip`, answered 404 by hand and wasn't read.
- The two CCU 2022 files' addresses are recorded: both sit in DENSO's `navi_2022model_rev` folder, so they fit the Multimedia (2022 or later) entry, which wasn't opened.
