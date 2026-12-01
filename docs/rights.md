# What you can and can't do

Three sets of rules sit on a US Entune 3.0 head unit: the open source licences on some of its software, Toyota's own licence on the rest, and the US law against breaking digital locks. This page quotes what each one says. Everything here was read on 25 Nov 2026.

These are notes, not legal advice. Nobody with legal training has checked them. Where the texts are silent or pull against each other, this page says so and stops there. It covers US rules only.

## At a glance

"Silent" means the text read here doesn't speak to it. It doesn't mean yes.

| What you might do | Open source licences | Toyota's licence | US law on digital locks |
|---|---|---|---|
| Install Toyota's own update from a USB stick | silent | allows it (section 9) | silent: no lock is broken |
| Get, read, change and share the source of the listed GPL and LGPL parts | allow it (GPL sections 1 and 2) | points to those parts' own licences (section 5) | silent |
| Copy or pass on Toyota's own software or its update files | silent for Toyota's own programs | forbids it (section 7 a and e) | silent |
| Change the software on the unit | allow changing the GPL and LGPL parts; whether the unit has to accept them isn't settled here | forbids changing "the Software" (section 7 b) unless the law or Toyota allows it | the texts pull apart; see [how they fit together](#how-they-fit-together) |
| Reverse engineer Toyota's own programs | LGPL section 6 has a rule for programs that use an LGPL library | forbids it (section 7 c) unless the law or Toyota allows it | one narrow allowance, for making programs work together (section 1201 f) |
| Get past a lock, such as decrypting an update file | silent | forbids it (section 7 f) | banned, unless an exemption fits (three might; each has limits) |
| Make or hand out a tool that gets past a lock | silent | forbids making "any workaround" (section 7 f) | banned separately, and the exemptions don't reach it |

## The open source licences

**What they cover.** The unit's own Software Information screen lists its open source parts with a licence beside each one: 51 entries were read off it ([software-information](software-information.md)). For 47 a version was read: the GPL version 2 (17), the LGPL version 2.1 (26) or the LGPL version 2.0 (4), a few of them "or later" and some marked unsure. Two show only "LGPL", with no version read, and two show no licence read. None of the 47 is under version 3 of either licence; the other four can't be said. The licences cover those parts and nothing else on the unit.

**The GPL, version 2** ([text](https://www.gnu.org/licenses/old-licenses/gpl-2.0.txt)):

- Running a program is free: "The act of running the Program is not restricted".
- You can share the source: "You may copy and distribute verbatim copies of the Program's source code as you receive it, in any medium", keeping the notices with it (section 1).
- You can change it: "You may modify your copy or copies of the Program or any portion of it", and pass the changes on under the same licence (section 2).
- Whoever ships it as a built program owes the source. They can send it along, or give "a written offer, valid for at least three years, to give any third party, for a charge no more than your cost of physically performing source distribution, a complete machine-readable copy of the corresponding source code" (section 3).
- The source has to be the real thing: "all the source code for all modules it contains, plus any associated interface definition files, plus the scripts used to control compilation and installation of the executable" (section 3).
- Nobody can add limits on top: "You may not impose any further restrictions on the recipients' exercise of the rights granted herein" (section 6).

The screen's notice is how Pioneer does the source part: it gives an address, and the source is there ([software](software.md#pioneers-source-release)). Whether what's published is complete for what's on the unit wasn't checked.

Whether "installation" in that last quote means a device has to accept a changed copy isn't something these notes can settle. The licence's own subject is copying, changing and sharing.

**The LGPL, version 2.1** ([text](https://www.gnu.org/licenses/old-licenses/lgpl-2.1.txt)) lets a program that isn't open source use an LGPL library, with a condition on that program's own terms (section 6):

> you may also combine or link a "work that uses the Library" with the Library to produce a work containing portions of the Library, and distribute that work under terms of your choice, provided that the terms permit modification of the work for the customer's own use and reverse engineering for debugging such modifications.

It also asks that the user be able to swap in a changed copy of the library. One way it names is "a suitable shared library mechanism" that "will operate properly with a modified version of the library, if the user installs one".

Qt 5.4.2 is on the unit's list under the LGPL version 2.1. If Toyota's or Pioneer's own programs on the unit use it, section 6 would apply to them. Nothing read here shows whether they do.

**What these licences don't give.** They don't cover Toyota's or Pioneer's own programs. And other open source licences, such as MIT and Apache 2.0, carry no right to source at all ([software](software.md#agls-licences)).

## Toyota's licence

Toyota's [vehicle software end user license agreement](https://www.toyota.com/content/dam/toyota/privacyvts/pdf/vehicle-software-end-user-license-agreement.pdf) covers the software installed on Toyota vehicles made for the continental United States, Alaska and Hawaii, updates included. The PDF was made on 10 Aug 2021. Whether this is the wording a 2020 Corolla's owner agreed to isn't known, and what the unit shows at the Agree step of an update wasn't captured.

- **It's a licence, not a sale** (section 3): "Neither the Software nor Services have been or are sold to you. Rather, this Agreement grants you a limited, non-exclusive and revocable license: (i) to use the Software solely as installed and updated by, on behalf of, or as permitted by Toyota".
- **Open source parts** (section 5): the vehicle "may contain free/open source software". Then: "To the extent the Toyota provides any FOSS under terms that differ from underlying licenses associated with the FOSS, those terms are offered by Toyota alone." More on it is "provided via the Additional Terms – typically, in your Vehicle's Owner's Manual(s)".
- **What it forbids** (section 7). The list opens with a carve-out: "Except as expressly permitted in this Agreement, by applicable law (notwithstanding the limitations below), as Toyota or an applicable Service Provider may expressly otherwise permit, you shall not:"
  - "copy the Software or Services"
  - "modify, translate, adapt, or otherwise create derivative works or improvements"
  - "reverse engineer, disassemble, decompile, decode, or otherwise attempt to derive or gain access to the source code of the Software or Services, or any part thereof"
  - "rent, lease, lend, sell, sublicense, assign, distribute, publish, transfer, or otherwise make available the Software or Services"
  - "remove, disable, circumvent, or otherwise create or implement any workaround to any copy protection, rights management, or security features in or protecting the Software or Services"
- **Updates** (section 9). Updating from a USB drive is in the agreement, with the instructions at [toyota.com/firmware-updates](https://www.toyota.com/firmware-updates). It warns that "you will not be able to revert back to the prior version of your Vehicle's software once the Update is finished".
- **Disputes** go to "mandatory and binding individual arbitration", by the notice at the top.

Toyota's [Connected Services Terms of Use](https://www.toyota.com/content/dam/toyota/privacyvts/pdf/connected-services-terms-use.pdf) (effective 16 Sep 2025) are about the services, not the software on the unit. One line matters here, in section 2: "The Services may not work if: (i) the System or Software has been modified or tampered with, or with devices plugged into the vehicle electrical system or diagnostic port".

## US law on digital locks

**The ban.** [17 U.S.C. 1201](https://www.copyright.gov/title17/92chap12.html) has two parts that matter here:

- On the act, section (a)(1)(A): "No person shall circumvent a technological measure that effectively controls access to a work protected under this title."
- On tools, section (a)(2): "No person shall manufacture, import, offer to the public, provide, or otherwise traffic in any technology, product, service, device, component, or part thereof" that is mainly for getting past such a measure.

**The exemptions.** Every three years the Librarian of Congress lists kinds of use the ban on the act won't apply to. The list is [37 CFR 201.40](https://www.ecfr.gov/current/title-37/section-201.40), last changed on 28 Oct 2024. Three entries could touch a head unit.

Vehicle repair and modification, (b)(13):

> Computer programs that are contained in and control the functioning of a lawfully acquired motorized land vehicle or marine vessel such as a personal automobile or boat, commercial vehicle or vessel, or mechanized agricultural vehicle or vessel, except for programs accessed through a separate subscription service, when circumvention is a necessary step to allow the diagnosis, repair, or lawful modification of a vehicle or vessel function, where such circumvention is not accomplished for the purpose of gaining unauthorized access to other copyrighted works.

Vehicle data, (b)(14), new in 2024. It covers the same programs, "to allow vehicle or vessel owners and lessees, or those acting on their behalf, to access, store, and share operational data, including diagnostic and telematics data".

Security research, (b)(18):

> Computer programs, where the circumvention is undertaken on a lawfully acquired device or machine on which the computer program operates, [...] solely for the purpose of good-faith security research.

It defines that as "accessing a computer program solely for purposes of good-faith testing, investigation, and/or correction of a security flaw or vulnerability, where such activity is carried out in an environment designed to avoid any harm to individuals or the public", with what's learned "used primarily to promote the security or safety" of that kind of device and "not used or maintained in a manner that facilitates copyright infringement".

What to know about them:

- **They lift the ban on the act only.** The section's opening says the prohibition "set forth in 17 U.S.C. 1201(a)(1)(A) shall not apply". It doesn't mention the ban on tools.
- **They aren't a shield against other laws.** Both vehicle entries end: "Eligibility for this exemption is not a safe harbor from, or defense to, liability under other applicable laws". The security research entry says the same and names the Computer Fraud and Abuse Act.
- **Each has a purpose built in.** Repair, diagnosis or "lawful modification of a vehicle or vessel function". Getting at "operational data". Good-faith security research. Whether reading a head unit's software out of curiosity fits any of them isn't something this page can say.
- **Head units aren't singled out.** Some news write-ups say the vehicle exemption leaves out entertainment systems. The word "entertainment" isn't in the section as it stands. In the [2024 rule](https://www.federalregister.gov/documents/2024/10/28/2024-24563/exemption-to-prohibition-on-circumvention-of-copyright-protection-systems-for-access-control) that set it, the word turns up once, in the name of a trade group that opposed a different exemption. What it does leave out is "programs accessed through a separate subscription service". What earlier versions of the section said wasn't checked.
- **They can change.** The section's source note lists changes on 27 Oct 2000 (the first rule), 31 Oct 2003, 27 Nov 2006, 27 Oct 2009, 27 Jul 2010, 6 Aug 2010, 26 Oct 2012, 25 Aug 2014, 28 Oct 2015, 26 Oct 2018, 28 Oct 2021 and 28 Oct 2024 ([sources](sources.md#other-pages)). That list is from the 2025 printed edition; eCFR's current page wasn't compared. In 2024 the repair and security research entries were renewed with nobody opposing.

**Written into the law itself.** Section 1201(f) lets someone who "has lawfully obtained the right to use a copy of a computer program" get past a lock on part of it "for the sole purpose of identifying and analyzing those elements of the program that are necessary to achieve interoperability of an independently created computer program with other programs". Section 1201(j) covers security testing done "with the authorization of the owner or operator" of the computer.

**Is an update file locked?** Its system half looks encrypted, but that isn't proven ([updates](updates.md#inside-one-update-file)). If it is, getting past that is the act this law is about.

## How they fit together

Only what the texts themselves say about each other:

- Toyota's licence gives way to the law by its own words: its list of don'ts applies "except as expressly permitted [...] by applicable law".
- Toyota's licence gives way to the open source licences for the open source parts: where its terms differ, "those terms are offered by Toyota alone".
- The GPL doesn't let anyone add limits to the rights it grants.
- The federal exemptions say they aren't a defence under "other applicable laws". They don't mention licences or contracts at all.

What that leaves open:

- Whether a licence term still binds where an exemption lifts the ban on the act.
- Whether changing a GPL part on the unit is a "lawful modification of a vehicle or vessel function".
- Whether Toyota's ban on reverse engineering holds for a program that uses an LGPL library, given the LGPL's section 6.

None of those is settled here.

## What this repo holds

- Notes, with a source on every claim. No firmware, no keys and no tool for getting past a lock. The one scramble that was undone is described in [updates](updates.md#its-payload-is-a-repeating-key-xor), without its value.
- From the update files read here: the readable header fields (Model IDs, versions, part names, sizes, release notes, offsets and the raw bytes of a few header numbers), the first two bytes of one payload and the magic words of two containers, a few file and voice names and one certificate's subject from the readable voice data, SHA-256 hashes for eight of the ten files, and measurements of the parts that can't be read. The navigation file's scrambling was undone to test it ([updates](updates.md#its-payload-is-a-repeating-key-xor)); the value that undoes it isn't printed, and nothing from under it is quoted.
- From Pioneer's source release: notes on source Pioneer itself published, under the GPL, the LGPL and a few BSD-licensed files.
- Links to other people's projects ([related](related.md)). Some of those are tools for other head units, and the page says what each one does. None is copied in here.

## Not read

- What the unit shows at the Agree step of an update.
- The licence text on the unit's own screen past the opening of the GPL ([software-information](software-information.md)).
- The owner's manual's own "additional terms" for the head unit.
- State law, and any country's law but the US's.
- The earlier versions of 37 CFR 201.40.

## How each part is known

The grades are the four that [sources](sources.md) defines. A part that mixes two has a row for each.

| Part of this page | Grade | Rests on |
|---|---|---|
| The "At a glance" table | Worked out | the page's own reading of the texts below; nobody with legal training has checked it |
| The count of 51 entries, 47 versions and the licence tally | Worked out | a tally of the partial reading of the Corolla's Software Information screen ([software-information](software-information.md)) |
| What the GPL version 2 and LGPL version 2.1 say | Read in a document | the Free Software Foundation's texts, sections as cited |
| That LGPL section 6 would apply if Toyota's or Pioneer's programs use Qt | Worked out | Qt on the screen's list and the licence text; the page says nothing read shows whether they do |
| That Pioneer gives an address for the source, and the source is there | Read in a document | Pioneer's file list ([software](software.md#pioneers-source-release)); whether it's complete for the unit wasn't checked |
| What Toyota's licence says (sections 3, 5, 7 and 9, and arbitration) | Read in a document | Toyota's vehicle software licence, a PDF made on 10 Aug 2021; whether it's the wording the 2020 owner agreed to isn't known |
| What the Connected Services Terms of Use say | Read in a document | section 2 of the terms effective 16 Sep 2025 |
| What 17 U.S.C. 1201 says, including (f) and (j) | Read in a document | the Copyright Office's text of chapter 12 |
| What 37 CFR 201.40 says, and its list of changes | Read in a document | the section as printed in the 2025 edition; eCFR's current page wasn't compared |
| That the word "entertainment" isn't in the section, and appears once in the 2024 rule | Read in a document | the section and the Federal Register's 2024 rule |
| That some news write-ups say the vehicle exemption leaves out entertainment systems | Secondhand | the page names no write-up; none was read |
| That the 2024 renewals were unopposed | Read in a document | the page doesn't say which document this line comes from |
| That an update file's system half may be encrypted | Worked out | [updates](updates.md#inside-one-update-file); the page says it isn't proven |
| "How they fit together" and its open questions | Worked out | the quotes above set side by side; nothing is settled |
