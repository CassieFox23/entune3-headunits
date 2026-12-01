# The chips and their manuals

Which chips run these head units, what their makers publish about them, and what those documents say. Everything here was read on 25 Nov 2026. Citations are APA 7 author–date with page or section numbers, and the full references are in [sources](sources.md#chip-manuals).

The manuals themselves aren't in this repo. Renesas's notice says its documents may not be "reproduced or duplicated in any form, in whole or in part, without prior written consent" (Renesas Electronics Corporation [Renesas], 2015, Notice, item 11). The links are in the references.

## Which chip

- The Corolla's Audio unit, part `86140-12350`, is filed as `AJDK102`, going by the labels on two used units ([identify](identify.md#which-one-the-audio-unit-is)). The processor's lid in that filing's board photos reads `7794`, and so does the one in `AJDK104`'s; `AJDK101`'s first line does too. That matches the E2's part name, R8A7794, on four digits, with no "R8A" or maker's name printed ([identify](identify.md#what-the-board-photos-show)).
- Pioneer's source release has four boards on three Renesas chips ([software](software.md#pioneers-source-release)). Renesas sells them as R-Car Gen2 parts, and each has a sibling in Renesas's RZ/G1 line:

| Board | Chip | Renesas name | Sibling |
|---|---|---|---|
| Dione | R8A7794 | R-Car E2 | RZ/G1E (R8A7745) |
| Mimas, Rhea | R8A7793 | R-Car M2-N | RZ/G1N (R8A7744) |
| Titan | R8A7791 | R-Car M2-W | RZ/G1M (R8A7743) |

The names come from Renesas's product pages and the Linux kernel's own lists (Renesas, n.d.-a, n.d.-b; Linux kernel contributors, 2026). Why the RZ/G1 parts count as siblings is [below](#the-rzg1-siblings). The RZ/G1N goes with the M2-N by name only.

- The Corolla's Audio unit is probably Dione, so probably an E2 ([software](software.md#which-board-is-the-corollas-audio-unit)). The `7794` lids point the same way, though they're on the units Pioneer sent to the lab, not the car's own.
- NXP's i.MX 6 chips turn up only in relatives: the Android Camry unit DiPlay-Pioneer describes ([software](software.md#an-android-exception)), aftermarket Pioneer units ([related](related.md#pioneer-aftermarket-head-units)) and a CarPlay dongle ([related](related.md#wireless-carplay-and-android-auto-dongles)). Nothing read ties one to a Toyota FCC ID.

## Five kinds of document

| Kind | Who it's for | What's in it |
|---|---|---|
| Datasheet (NXP) | Circuit board designers | What's inside, power and timing numbers, the pins, how it boots |
| Individual manual (Renesas) | Board designers | One chip's overview and its pins |
| Common manual (Renesas) | Programmers | How every built-in block works, register by register, for a whole family |
| Electrical characteristics (Renesas) | Board designers | Voltages and timings. For R-Car it's a separate document |
| Reference manual (NXP) | Programmers | NXP's version of the common manual |

The E2 manual lays out the Renesas set itself: its own pages, the R-Car Gen2 common manual, and electrical characteristics "provided as separate technical information" (Renesas, 2015, How to Use This Manual).

## What's open and what isn't

![A tree from the chips to their manuals: Renesas R-Car Gen2, the RZ/G1 siblings and NXP i.MX 6, with each document marked open, under NDA or not found](diagrams/chip-manuals.png)

Each document's status is what was found on 25 Nov 2026. Documents behind a login are left out of the picture; the table below still lists them. The electrical characteristics are "separate technical information" in the E2 manual, and nobody searched for them. The RZ/G1N's link to the M2-N is by name only.

[Explorable version](diagrams/chip-manuals.html)

| Document | Number and revision | Pages | Open? |
|---|---|---|---|
| R-Car E2 hardware manual | R01UH0609EJ0110, Rev 1.10, Oct 2015 | 138 | Yes |
| R-Car Gen2 common manual | R01UH0501EJ0102, Rev 1.02 when the E2 manual was printed | – | Login wall |
| R-Car Gen2 electrical characteristics | none given | – | Not found |
| R-Car M2-N and M2-W manuals | – | – | None found |
| RZ/G series common manual | R01UH0543EJ0100, Rev 1.00, Sep 2016 | 4,019 | Yes, as a zip |
| RZ/G1E hardware manual | R01UH0544EJ0100, Rev 1.00, Sep 2016 | 141 | Yes |
| RZ/G1M hardware manual | R01UH0626EJ0100, Rev 1.00, Sep 2016 | 184 | Yes |
| RZ/G1N hardware manual | R01UH0628EJ0100, Rev 1.00, Sep 2016 | 172 | Yes |
| i.MX 6Solo/6DualLite automotive datasheet | IMX6SDLAEC, Rev 9, Nov 2018 | 169 | Yes |
| i.MX 6Dual/6Quad automotive datasheet | IMX6DQAEC, Rev 6, Nov 2018 | 170 | Yes |
| i.MX 6 reference manuals | IMX6SDLRM Rev 5 and IMX6DQRM Rev 6, May 2020 | – | NXP account |

- **The Gen2 common manual.** The E2 manual lists it by number and says more detail "may" need a non-disclosure agreement (Renesas, 2015, How to Use This Manual). A renesas.com address built from the manual's name, `https://www.renesas.com/en/document/mah/r-car-series-2nd-generation-users-manual-hardware`, sends you to a myRenesas login, while the same kind of address for the M2-N and M2-W manuals answers 404. That address was guessed, so which document sits behind it isn't confirmed, and whether a free account opens it isn't known.
- **M2-N and M2-W.** Renesas's M2 page lists no document in its HTML (Renesas, n.d.-b), two guessed addresses answered 404, and two web searches found none.
- **NXP.** The reference manuals are marked "Account Required" on NXP's product pages, which were read through a fetch tool, not directly (NXP Semiconductors [NXP], n.d.-a, n.d.-b). `curl` got NXP's "page not available" for the datasheet PDFs while the fetch tool got the files. Why isn't known.

## The R-Car E2, from its own manual

The public E2 manual is an overview, then pin functions. What it says, by job:

- **Processors.** Two Arm Cortex-A7 cores at up to 1.0 GHz, with 512 KB of level 2 cache, NEON and Arm's security extension. The second core is marked "option". There's also an optional SuperH SH-4A core at up to 780 MHz (Renesas, 2015, p. 1-3). Pioneer's source release lists two Cortex-A7 cores for Dione ([software](software.md#pioneers-source-release)), which fits a part with the second core.
- **Memory.** One 32-bit DDR3 or DDR3L channel at up to DDR3-1333, holding up to 2 GB. On-chip RAM of 72 KB and 4 KB, and an optional 256 KB Secure RAM (pp. 1-6, 1-8). Dione's device tree gives 1013 MiB, inside that limit.
- **Graphics and display.** A PowerVR SGX540 at 260 MHz. A display unit with two RGB888 outputs, up to 4095 × 2047. A timing controller for an LCD panel, two video inputs and a distortion-correction engine (pp. 1-9, 1-10).
- **Video.** The VCP3 codec encodes and decodes H.264 up to 1920 × 1080 at 60 frames a second, and decodes MPEG-2, MPEG-4, VC-1 and VP8 (p. 1-12).
- **Sound.** An optional Audio DSP, six sample-rate converters, ten serial sound ports, MediaLB+ for a MOST audio network, and optional DTCP copy protection (pp. 1-13 to 1-15). Dione's device tree keeps 16 MB back for an audio signal processor ([software](software.md#where-the-parts-live)), and Pioneer's layer has an `adsp-module` recipe ([software](software.md#pioneers-source-release)). That fits the Audio DSP, though nothing read names it.
- **Storage.** Two USB 2.0 ports, one host only and one host or device. Three SD ports, an option. An MMC interface that can drive eMMC (p. 1-16).
- **Car and network.** Two CAN channels, IEBus, Ethernet AVB and an Ethernet MAC (p. 1-17), plus speed-pulse and gyro inputs, DARC, an IR receiver and a TS interface (p. 1-2). Pioneer's published kernel has no CAN support switched on, and Keen Lab found CAN on a separate board of small controllers in a Lexus unit ([software](software.md#what-the-kernel-is-set-up-for)). So the chip has CAN controllers that the published kernel doesn't drive.
- **Security.** An optional crypto engine: RSA and Diffie-Hellman, SHA-1, SHA-256 and MD5, and DES, 3DES and AES (p. 1-19). An optional secure watchdog, secure timer and secure up-time clock, and TrustZone in the interrupt controller (pp. 1-8, 1-18). The manual doesn't mention secure boot. Whether Pioneer's part has these options, or uses them, isn't known.
- **Boot.** The pin notes say the boot pins are "LBSC area 0 or QSPI", that is a ROM on the external bus or a serial flash, and send you to a Booting section in the common manual (p. 4-18). Pioneer's U-Boot names an S25FL164K serial flash ([software](software.md#where-the-parts-live)), which fits the QSPI route.
- **Package and power.** `FC-BGA2121-501`, made on a 28 nm process. The core runs at 1.03 V, and the chip is rated for –40 to 85 °C around it (p. 1-23).
- **What it leaves out.** Section 3, the pin assignment and mode-pin settings, says an NDA is required, and every pin number in the tables is "omitted" for the same reason (pp. 3-1, 4-1). So the public E2 manual tells you which jobs share a pin, but not where that pin is on the chip.

![The R-Car E2's blocks grouped by job, with the ones the RZ/G1E lacks and the ones Renesas marks optional picked out](diagrams/e2-blocks.png)

The E2's blocks grouped by job, drawn from its manual's section 1. This isn't Renesas's own layout. An arrow only means "on the bus", not a direction data flows. The colours:

| Colour | Meaning |
|---|---|
| Green | In both the E2 and the RZ/G1E |
| Lavender | In both, and the E2 manual marks it "option" |
| Pink | E2 only, not in the RZ/G1E |
| Peach | E2 only, and marked "option" |

[Explorable version](diagrams/e2-blocks.html)

## The RZ/G1 siblings

The RZ/G1 chips are a second Renesas line, "for Rich Graphics Applications" on their covers, and their manuals are free.

- **Why they count as siblings.** The Linux kernel builds one pin-control file, `pfc-r8a7794.c`, for both the E2 and the RZ/G1E, and another, `pfc-r8a7791.c`, for the M2-W, M2-N, RZ/G1M and RZ/G1N (Linux kernel contributors, 2026, `drivers/pinctrl/renesas/Makefile`). The first lines of those files name two pairs: r8a7794 with r8a7745, the E2 with the RZ/G1E, and r8a7791 with r8a7743, the M2-W with the RZ/G1M. Nothing read pairs the M2-N with the RZ/G1N; that pairing is by name only.
- **The E2 minus its car parts.** Side by side, the RZ/G1E's block diagram is the E2's with 18 blocks gone: the SH-4A, Secure RAM, MediaLB+ and its buffer memory, IEBus, the TS interface, the secure watchdog, timer and up-time clock, the distortion-correction engine, the Audio DSP, DTCP, the gyro and speed-pulse inputs, DARC, the timing controller, the crypto engine and the IR receiver. Every other block has the same name (Renesas, 2015, p. 1-2; Renesas, 2016b, p. 1-2). Its CPU entry matches the E2's, security extension included, but without the "option" note on the second core (Renesas, 2016b, p. 1-3).
- **A trap in the PDFs.** The text layer of the RZ/G1 manuals still holds words for blocks their pages don't show, so text copied out of them gives the wrong answer. Everything here was checked on the rendered page.
- **The pin map.** The RZ/G1E manual prints what the E2's withholds: a ball-by-ball top view and the mode-pin table (Renesas, 2016b, pp. 3-1 to 3-3). Both chips' package is printed `FC-BGA2121-501`, and the E2's pin notes use the same mode-pin names, MD0 to MD14, MD18 to MD21, MDT0 and MDT1 (Renesas, 2015, p. 4-27). Whether the balls sit in the same places isn't said anywhere read.
- **The pin tables, row by row.** Table 4.1 in both manuals lists the same 340 pins, numbered 1 to 340 in the same order, with the same GPIO names and mode-pin marks, and the same first-function name on every row but two (pins 110 and 322, below). The RZ/G1E's adds a ball number to each pin; the E2's leaves that column empty (Renesas, 2015, Table 4.1; Renesas, 2016b, Table 4.1).

  Where they differ, the E2 has a function the RZ/G1E marks "Reserved" or blank: the timing controller's `LCDOUT` pins, the TS interface, the gyro input, IEBus, MediaLB+, the speed-pulse input, the IR receiver and FM-VICS. Those match the blocks the RZ/G1E lacks, except FM-VICS, which the block list doesn't name as such.

  Three rows stand out. On pin 110 the E2 names the debug pin `ASEBRK#/ACK` where the RZ/G1E has `ACK`. On pin 280 the RZ/G1E has `TPUTO1_B` in the slot where the E2 has FM-VICS's `BPFCLK_C`. And on pin 322 the E2's first function, `MLB_REF`, is "Reserved" on the RZ/G1E. The comparison was made on the PDFs' text and checked on the rendered pages for pins 110, 177, 280 and 322. Same pins, same order and same names strongly suggest one ball map, but they don't prove it.
- **Booting.** On the RZ/G1 chips, pins MD7 and MD6 pick the processor that boots, and MD3 to MD1 pick the boot device: a ROM on the external bus, or a serial flash on QSPI at 39 or 48.75 MHz, and on the RZ/G1E also 78 MHz. For the flash, the chip's own ROM copies the first 16 or 4 KB into on-chip RAM and jumps to it. The table has no SD or eMMC choice (Renesas, 2016a, sec. 18; Renesas, 2016b, p. 3-3). The E2's own pin notes name the same two sources, and Keen Lab found U-Boot in an 8 MB SPI NOR flash on its Lexus unit ([software](software.md#inside-a-related-unit)). For the E2 itself, an early manual for Renesas's SILK board gives the same eight MD3 to MD1 settings as the RZ/G1E's table, and sets SILK to boot from QSPI at 78 MHz ([below](#renesass-own-e2-boards)).
- **The common manual.** 4,019 pages in 63 sections, covering the RZ/G1H, G1M, G1N and G1E: clocks, reset, booting, memory, display, video, audio, CAN, Ethernet, SD and MMC, USB, timers, a thermal sensor and electrical characteristics (Renesas, 2016a). It's likely the nearest free stand-in for the locked R-Car Gen2 manual, since the chips share kernel drivers, but how near isn't known. It has no text on secure boot, which says nothing either way about the E2.
- **RZ/G1M.** Two Cortex-A15 cores, two DDR3L memory controllers, package `FC-BGA2727-831` (Renesas, 2016c, pp. 1-2, 1-22). Pioneer's Titan board, on the M2-W, has a second memory bank ([software](software.md#pioneers-source-release)), which fits a chip with two controllers.
- **RZ/G1N.** Downloaded, and only its cover was read (Renesas, 2016d).

## Renesas's own E2 boards

Renesas made two E2 boards for developers: Alt, and a cheaper one called SILK, sold as the R-Car E2 Application Development Board. Linux and U-Boot still carry board files for both (Linux kernel contributors, 2026, `arch/arm/boot/dts/renesas/r8a7794-alt.dts` and `r8a7794-silk.dts`; U-Boot contributors, 2026, `board/renesas/alt` and `board/renesas/silk`). Pioneer's source release keeps a 2017 copy of Alt's files right beside Dione's, in the same Linux and U-Boot trees (Pioneer Corporation, 2019, `PF.zip`), so the two can be set side by side:

| | Alt and SILK | Dione |
|---|---|---|
| Debug console | SCIF2. Today's Linux sets 115200 baud; Pioneer's 2017 copy of Alt sets 38400. On SILK it goes through a CP2102 USB-to-serial chip to a micro-USB socket | SCIF0 at 460800 baud, in U-Boot and in the quick-boot kernel line (`console=ttySC6`, which Dione's device tree maps to SCIF0), on pins `GP3_30` and `GP3_31` (below) |
| Boot flash | QSPI: a Spansion S25FL512S at 30 MHz in the device trees. SILK also has a 32-Mbit S25FL032P, picked with a switch | QSPI: a Spansion S25FL164K or a Macronix MX25L6433F, at 48.75 MHz on four data lines |
| eMMC | MMCIF, 8 bits wide. SILK's chip is a Micron MTFC8GLWDQ, 8 GB | U-Boot reaches its MMC device through the same MMCIF block, and its settings place two copies each of the kernel and the root file system there (A and B). The kernel's device tree describes MMCIF but leaves it switched off, and the quick-boot line's root is `/dev/fsd1`, a name not traced here |
| SD card | SDHI0 and SDHI1 on Alt, SDHI1 on SILK | SDHI0, with a card-detect line |
| Ethernet | The chip's own Ethernet MAC | An SMSC LAN9115 chip on the external bus |
| Memory | 1 GB | 1013 MiB |
| Audio | An Asahi Kasei AK4643 codec | Device-tree entries for an Asahi Kasei AK7738, an NXP Dirana3 and a Pioneer part called x8107 |

The Dione column is Pioneer's board files, not a reading of the car's own unit, which is still only probably Dione. Alt's U-Boot sets its pins through Renesas's pin tables (`r8a7794_pinmux_init`). Dione's writes raw values straight into the pin controller's registers, so its pin settings take decoding. That was done on 25 Nov 2026 with the pin tables in Pioneer's own kernel tree (`drivers/pinctrl/sh-pfc/pfc-r8a7794.c`), and the result was checked against the E2 manual.

- **Dione's console is on port pins `GP3_30` (receive) and `GP3_31` (transmit).** Dione's U-Boot file writes `0x00139249` to the `IPSR8` register, which sets the two fields that choose those pins' functions (`IP8[19:17]` and `IP8[22:20]`) to option 1, `SCIF0_RXD_C` and `SCIF0_TXD_C`. It writes `0x80040000` to `MOD_SEL3`, whose two-bit SCIF0 field becomes 2, the setting the kernel's tables pair with the `_C` pins. It writes `0xDFFFF9FF` to `GPSR3`, which turns bits 30 and 31 from GPIO over to the chosen function.
- **The E2 manual agrees.** Its pin list names `GP3_30` and `GP3_31` as `I2C0_SCL` and `I2C0_SDA` (Renesas, 2015, p. 4-24), and its option table gives `SCIF0_RXD_C` and `SCIF0_TXD_C` as option 1 for them (p. 5-36). So Dione hands the chip's I2C0 pins to its console. The other SCIF0 choices aren't selected: `_B` on `GP3_11` and `GP3_12`, `_D` on `GP3_27` and `GP3_28`, and the plain pair on `GP6_24` and `GP6_25`.
- **U-Boot is the only place these pins are chosen in the release.** Each of the three registers is written once in `dione.c`, and Dione's device tree only lists `scif0` as `serial6`, with no pin-group entry for it. What the shipped kernel does beyond that isn't shown.
- **That's port names, not pads.** The manual's pin list has a "Pin No." column, and it's empty. Which ball of the chip, and which pad on a board, carry these two is still unknown. The decode is of Pioneer's 2017 board files for Dione, and the car's own unit is still only probably Dione.

- **A schematic.** None was found. eLinux's SILK page, as archived in 2019, linked Renesas's own "Circuit Manual" (`R-Car_E2_ADB_CIRCUIT_REV2.4.pdf`) and "Hardware Manual" (rev 2.02) on renesas.com (eLinux.org contributors, 2016). Those addresses answer 404 now, and the Internet Archive has only redirects and 404 pages for them, no copy of the files. A schematic's E2 symbol would carry the ball numbers the E2 manual leaves out.
- **An early SILK manual.** silo.tips, a document-sharing site that isn't Renesas, shows the text of the SILK hardware manual's Rev 1.01 of 18 November 2014, marked "Preliminary" (Renesas, 2014). It was read as the site's page text, not as a PDF, and it's an older revision than the one eLinux linked. It has no ball numbers. It does give the E2's boot-device table, the mode-pin settings the public E2 manual leaves out, and its eight MD3 to MD1 settings are the same as the RZ/G1E's: 000 boots from a ROM on the external bus, 010, 100, 101 and 110 boot from QSPI at 48.75, 39, 78 and 39 MHz, and the rest are reserved. It sets SILK's pins to 101. It also names SCIF2 as the board's debug serial port.

## The i.MX 6 datasheets

- **DualLite or Quad?** The i.MX 6DualLite has two Cortex-A9 cores and the 6Solo one (NXP, 2018b, p. 3). The 6Quad has four and the 6Dual two (NXP, 2018a, p. 5). DiPlay-Pioneer's notes call its Camry unit's chip an "NXP i.MX6 DualLite" with "4× Cortex-A9" (gggggggg9910, 2026). Those two don't fit together, so that chip may be a 6Quad. The table in [software](software.md#an-android-exception) quotes the notes as written.
- **Package.** Both are 21 × 21 mm ball-grid parts with a 0.8 mm pitch (NXP, 2018a, p. 1; NXP, 2018b, p. 1).
- **Boot.** Both list the same boot sources: SPI flash, NOR or OneNAND, NAND, SD and MMC at 1, 4 or 8 bits, I2C and USB. The 6Dual/6Quad adds SATA (NXP, 2018a, sec. 5.2; NXP, 2018b, sec. 5.2). The SD route fits fail0verflow's AVIC-5000NEX, whose software sits on an internal microSD card ([related](related.md#pioneer-aftermarket-head-units)).
- **Secure boot.** Both have a boot ROM "including HAB", NXP's High Assurance Boot, and the 6Dual/6Quad datasheet's entry for that ROM reads "Supports secure and regular Boot Modes" (NXP, 2018a, pp. 7, 17; NXP, 2018b, p. 7). Whether any of these units turns it on isn't known.
- **Not covered.** The Carlinkit dongle in [related](related.md#wireless-carplay-and-android-auto-dongles) uses an i.MX6 UltraLite, which neither datasheet covers.

## What these don't settle

- Whether `7794` on the lid means the R8A7794 for certain, and whether the car's own unit has the same chip as the lab's.
- Which of the E2's "option" blocks Pioneer's part has.
- Whether the E2 has secure boot, and whether it's used.
- Whether the E2's balls sit where the RZ/G1E's do. The pin tables match row for row, but no E2 ball map or schematic was found.
- Which ball of the chip, and which pad on a board, carries Dione's console. Its pins are `GP3_30` and `GP3_31` ([above](#renesass-own-e2-boards)), but no ball map or schematic says where they go.
- What the R-Car Gen2 common manual adds over the RZ/G one.

## What was read

| Document | What was read |
|---|---|
| R-Car E2 manual | Front matter. Section 1: the overview, the block diagram (as a picture) and the specification list, most in full and the rest by search. Sections 2 and 3, one page each. Section 4's legends and notes, and Table 4.1 compared with the RZ/G1E's line by line, by script, with four rows also checked as pictures. Section 5, the pin controller's registers, was read only for pages 5-12 and 5-36, the rows for `GP3[30]` and `GP3[31]` and their `IP8` options, after a search for SCIF0 (page 4-24, the pin list, too). |
| RZ/G1E manual | The block diagram, CPU and mode-pin pages, as pictures. Table 4.1, compared with the E2's. The rest searched. |
| RZ/G1M manual | The block diagram and package pages, as pictures. |
| RZ/G1N manual | The cover. |
| RZ/G common manual | The contents. Section 18, booting, with pages 18-2, 18-3 and 18-5 as pictures. The whole text searched for "secure boot". |
| IMX6SDLAEC | Cover, contents, ordering table, features, section 5.2. |
| IMX6DQAEC | Cover, contents, features, section 5.2. |
| Linux kernel | `drivers/pinctrl/renesas/Makefile` and `Kconfig`, the first lines of `pfc-r8a7791.c` and `pfc-r8a7794.c`, `Documentation/devicetree/bindings/soc/renesas/renesas.yaml`, and Alt's and SILK's device trees. |
| U-Boot | `board/renesas/alt/alt.c`, `board/renesas/silk/silk.c`, their `configs/*_defconfig`, `include/configs/*.h` and `*-u-boot.dts` files. |
| Pioneer's `PF.zip` | From the `dione` tarball: the 2017 copies of `r8a7794-alt.dts`, `r8a7794-dione.dts`, `r8a7794-dione.dtsi` and `pioneer-board.dtsi`, U-Boot's `include/configs/alt.h` and `dione.h`, `board/renesas/alt/alt.c` and `board/pioneer/dione/dione.c`. |
| SILK hardware manual, Rev 1.01 | silo.tips' page text: the contents, the mode-pin, QSPI, eMMC and debug-serial sections. |
| eLinux | Archived copies of the Alt page (last edited 10 November 2017) and the SILK page (captured 21 September 2019). The live pages ask a browser to pass a bot check. |

## How each part is known

The grades are the four that [sources](sources.md) defines. A part that mixes two has a row for each.

| Part of this page | Grade | Rests on |
|---|---|---|
| That part `86140-12350` is filed as `AJDK102` | Seen on a real unit | the labels on two used units, from two sellers' photos; neither is the car's own unit |
| That the `7794` lid is the R8A7794 | Worked out | four digits on a lid in the filings' photos, with no "R8A" or maker's name printed |
| Pioneer's four boards, their chips and Renesas's names for them | Read in a document | Pioneer's source release, Renesas's product pages and the Linux kernel's lists |
| That the Corolla's Audio unit is probably Dione and an E2 | Worked out | the `7794` lids and the board pointers on [software](software.md#which-board-is-the-corollas-audio-unit); the lids are on the lab's units, not the car's |
| Where i.MX 6 chips turn up | Worked out | a summary of other pages; each carries its own grade, and nothing read ties one to a Toyota FCC ID |
| The table of five kinds of document | Worked out | the page gives no source for who each kind is for; only the E2 manual's own account of its set is cited |
| Document numbers, revisions and page counts | Read in a document | the manuals and datasheets named in the table |
| Which documents are open, behind a login or not found | Worked out | attempts to fetch them on 25 Nov 2026; the Gen2 address was guessed, and NXP's pages were read through a fetch tool |
| What the R-Car E2 has, block by block | Read in a document | Renesas's E2 manual, by page |
| That the Audio DSP and CAN fit Pioneer's `adsp-module` and a kernel with no CAN | Worked out | the E2 manual set beside Pioneer's files and Keen Lab; the page says nothing read names the DSP |
| Why the RZ/G1 chips count as siblings | Read in a document | the Linux kernel's pin-control files; the RZ/G1N pairing is by name only |
| The 18 blocks the RZ/G1E lacks, and the pin table comparison | Worked out | the two manuals compared; checked on rendered pages for a few pins, and the page says it doesn't prove one ball map |
| What the RZ/G1 manuals say on booting, and the common manual's size and contents | Read in a document | the RZ/G manuals, by section and page |
| That the common manual is the nearest free stand-in for the locked one | Worked out | shared kernel drivers; the page says how near isn't known |
| The RZ/G1M and RZ/G1N | Read in a document | the G1M's block diagram and package pages; only the G1N's cover was read |
| The Alt and SILK columns of the board table | Read in a document | Linux and U-Boot board files, device trees and Pioneer's `PF.zip` |
| The SILK manual's boot-device table | Secondhand | silo.tips' page text of a preliminary revision, not Renesas's own file |
| What eLinux said about the SILK and Alt pages | Secondhand | archived wiki pages; the live pages weren't read |
| Dione's console pins `GP3_30` and `GP3_31` | Worked out | the register values in Pioneer's U-Boot file, decoded with Pioneer's kernel tables and checked against the E2 manual |
| That no schematic was found | Worked out | the dead eLinux links and the archive's 404 pages |
| The i.MX 6 datasheet entries | Read in a document | NXP's two automotive datasheets, in the parts listed under "What was read" |
| That DiPlay-Pioneer's chip may be a 6Quad | Worked out | the notes' "DualLite" and "4× Cortex-A9" set against the datasheets; the notes are one developer's own, not checked here |
