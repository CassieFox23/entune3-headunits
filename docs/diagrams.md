# Diagrams

Six pictures of what these notes say so far, drawn from the pages themselves: five on 25 Nov 2026 and the last on 1 Dec 2026. Each one shows only what a page already says, and marks what isn't known.

Under each picture is a link to an explorable version. That's an HTML file: download it and open it in a browser, and you can zoom and click a box for its details.

## What's inside the unit

![Boxes for the bootloader, kernel, system and apps of an Entune 3.0 Audio unit, with the three chips its drivers point at, coloured by where each fact comes from](diagrams/inside-the-unit.png)

Software from the bootloader up, and the three chips its drivers point at. The colour of a box says where the fact comes from: the unit's own screen, Pioneer's source release, both, or only implied by a driver. The board is probably Pioneer's Dione ([software](software.md#which-board-is-the-corollas-audio-unit)).

Not in the picture: the cellular module beside the head unit, and how the two are linked, which wasn't read.

[Explorable version](diagrams/inside-the-unit.html)

## Getting an update onto the unit

![A path from reading the Model ID in the car, to Toyota's owner portal, to a file on a USB stick, and back to the car for the install](diagrams/update-workflow.png)

The path one update took on 24 Nov 2026: Model ID `17TDT0NA-EA12` on version 1005, the owner portal, a FAT32 USB 2.0 stick, then version 1010 about ten minutes later ([updates](updates.md#installing-it-on-a-real-unit)). The dashed line is the dealer route, which wasn't tried.

[Explorable version](diagrams/update-workflow.html)

## Two update files taken apart

![A tree of two update files, each split into a plain header with its parts table and an unreadable system section, and one with a readable voice data section](diagrams/kwi-files.png)

The Corolla's file and a 2018 Camry's, part by part ([updates](updates.md#the-header-byte-by-byte)). The numbers after each part are the header's own and look like sizes.

[Explorable version](diagrams/kwi-files.html)

## Entune 3.0 and one unit, by date

![A timeline in four rows, Pioneer, Toyota, others and this unit, running from 2017 to 2026](diagrams/entune3-timeline.png)

Every date here is a day. The clock times are placeholders, and each title starts with its year because the axis shows only month and day. The long quiet stretch before 2026 is squeezed.

Left off, because only a month is known: Toyota Canada says App Suite services were discontinued in October 2023.

[Explorable version](diagrams/entune3-timeline.html)

## The research map

![Three columns: sources, the repo's pages, and the open question each page leaves, joined by arrows](diagrams/research-map.png)

Which sources feed which page, and the open question each page leaves. The purple lines are first-hand, from the unit itself. The dashed lines are gaps. Each source is drawn to its main page, not to every page that uses it. It's a snapshot from 25 Nov 2026, so some of its wording is older than the pages, and the glossary and the check-your-unit page aren't on it, since neither has sources of its own. The next picture shows where they lead.

[Explorable version](diagrams/research-map.html)

## Where an owner starts

![check-your-unit.md on the left, with lines to identify.md, Toyota's bulletins, the unit's open source list, the glossary and Discussions, each labelled with the step that leads there](diagrams/owner-start.png)

Where each of the six steps on [check your own unit](check-your-unit.md) sends you: steps 1 to 3 and 5 to [identify](identify.md), step 4 to the bulletins, step 6 to [the unit's open source list](software-information.md), a word you don't know to the [glossary](glossary.md), and what you read, if you'd like to help, to a Model IDs post in Discussions.

[Explorable version](diagrams/owner-start.html)

## How they were made

- Drawn with [archify](https://github.com/tt-a1i/archify), which is MIT-licensed, from short description files, then recoloured by hand. Archify's automated checks ran on the versions before the recolouring.
- The pictures are the HTML files rendered in dark mode. The HTML files keep those dark colours even when your system or the viewer's own switch is set to light. This was checked on 1 Dec 2026 by rendering the research map in light mode; the other HTML files in `docs/diagrams/` carry the same colour block.
- The HTML files carry archify's viewer code and an embedded font under the SIL Open Font License.
