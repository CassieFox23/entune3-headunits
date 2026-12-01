# Which head unit do I have?

Every Entune 3.0 head unit shows a **Model ID** on its Software Update screen. That ID tells you the tier, and Toyota's service bulletins tell you who built it and which update file goes with it.

How each part of this page is known is in [a table at the end](#how-each-part-is-known).

## Read the Model ID

These are the steps from Toyota's own update procedure ([T-SB-0071-20 Rev1](sources.md#bulletins)), steps 1 to 5:

1. Start the engine.
2. Press the **Menu** button on the radio's faceplate, then select **Setup**.
3. Select **General**.
4. Scroll down and select **Software Update**.
5. Write down the **Model ID**. The software version is on the same screen.

On a 2020 Corolla the screen reads `Model ID DCU` with the ID beside it, then the Audio version under **Current** and **New** (New showed `–`). Its buttons are **Model Info**, **History** and **Check for Update**. **History** opens an Update History screen that lists each update item with its new version and its date. **Model Info** opens a Model Information screen with the Model ID, a **Parts No.** and a **SAM ID**, each labelled DCU. What the SAM ID is isn't known, and it may be unique to the unit, so leave it out when you share. What **Check for Update** looks at isn't known either.

The Model ID is the start of the update file's name. An ID of `17TDT0NA-EA62` takes a file like `17TDT0NA-EA62_1010.kwi`, where `1010` is the software version.

## What the ID means

The first eight characters give the tier. This is how the bulletins pair IDs with head units:

| ID starts with | Head unit |
|---|---|
| `17TDT0NA` | Entune 3.0 Audio |
| `17TDT1NA` | Entune 3.0 Audio Plus |
| `17TDT2NA` | Entune 3.0 Premium Audio |
| `17TMT2NA` | A second file that Premium Audio units take as well |
| `19TDT0NA` | Audio (the 2020–2021 units in T-SB-0025-21) |
| `19TDT1NA` | Audio **with SiriusXM**, or Audio Plus |
| `19TDT2NA` | Premium Audio |
| `17TDTENA` and `17TMTENA` | Premium Audio with the 12.3-inch screen, in the Highlander and Venza ([other models](#panasonic-2020-to-2022)) |

Three things to know:

- On the newer `19` units, a `1` doesn't always mean Audio Plus. [T-SB-0025-21](sources.md#bulletins) gives "Audio w/XM" units a `19TDT1NA` ID too.
- The Panasonic bulletins label the `17TDT…` file **DCU** and the `17TMT2NA` file **MEU** ([T-SB-0161-19 Rev1](sources.md#bulletins)). The bulletins don't spell the letters out. Keen Security Lab's write-up of a 2017 Lexus head unit does: the DCU is the Display Control Unit, the main unit, and the MEU is the Multimedia Extension Unit, which supplies map data ([software](software.md#inside-a-related-unit)).
- The `17` may be the platform's year. A Japanese advisory calls these "2017 Model Year DCUs" ([JVNVU#99396686](sources.md#other-pages)), and Pioneer's FCC names for its units are D172, D172G and D172G5 ([FCC IDs](#fcc-ids)). Pioneer's source for these boards has a kernel option named "17CY opening feature" and a comment about a "17CY" quick boot ([software](software.md#what-tells-the-four-boards-apart)). Nothing read here says outright what the `17` stands for.

### Who built it

The bulletins are titled by maker: Pioneer, Panasonic or Denso-Ten. In every one read for this repo, the head unit file's next two letters follow the maker:

| After the dash | Bulletin it appears in |
|---|---|
| `EA…` | Pioneer |
| `DA…` | Panasonic |
| `CA…` | Denso-Ten |

That's a pattern seen across [these bulletins](sources.md#bulletins), not something Toyota states. One exception: the `17TMT2NA-DA…` Premium file turns up in the Pioneer bulletins too.

## 2020 Corolla

From [T-SB-0071-20 Rev1](sources.md#bulletins) (Pioneer, July 2020, revised May 2021). All three tiers are in this Pioneer-titled bulletin, so a 2020 Corolla's head unit is most likely Pioneer-built whatever its tier. That's read from the bulletin's title. The Premium unit's second file has a `DA` code, the letters seen in Panasonic bulletins.

| Head unit | Model ID | Notes from the bulletin |
|---|---|---|
| Audio | `17TDT0NA-EA02` | 7-inch, with DCM |
| Audio | `17TDT0NA-EA12` | 8-inch, with DCM |
| Audio | `17TDT0NA-EA52` | 7-inch, without DCM |
| Audio | `17TDT0NA-EA62` | 8-inch, without DCM |
| Audio Plus | `17TDT1NA-EA02` | USA |
| Premium Audio | `17TDT2NA-EA02` and `17TMT2NA-DA02` | two files |

### Seen on a real unit

Read off the screens of one 2020 Corolla on 24 Nov 2026:

| | |
|---|---|
| Model ID | `17TDT0NA-EA12`: Audio, 8-inch, with DCM |
| Parts No. | `86140-12350`, the same number as in the warranty tables of T-SB-0143-18 Rev2 and T-SB-0160-19 |
| Software | Audio `1005`, then `1010` after the update that night ([updates](updates.md#installing-it-on-a-real-unit)) |
| Update History, afterwards | the row shown: Audio, New `1010`, 11/24/2026 |
| Faceplate buttons | HOME, MENU, AUDIO, MAP, POWER VOLUME |
| Wi-Fi | Setup has a Wi-Fi option (seen by the owner on 25 Nov 2026) |

Version 1005 is older than every Audio file in these bulletins: `_1008` in T-SB-0143-18 and T-SB-0160-19, then `_1010` in T-SB-0071-20. Those bulletins list fixes for Audio units on 1007, 1008 and 1009 or earlier, among them Apple CarPlay problems and the radio rebooting.

DCM is the built-in cellular module. Toyota's [2020 connected-services table](sources.md#toyota-pages) lists all three tiers for the 2020 Corolla, but not which trim got which.

### Which trim got which tier

Toyota's [launch press release for the 2020 Corolla sedan](sources.md#toyota-pages), from 15 November 2018, says:

| Trim | Head unit |
|---|---|
| L | Entune 3.0 Audio, 7-inch screen |
| LE | Entune 3.0 Audio, 8-inch screen |
| SE | Entune 3.0 Audio, 8-inch screen. Audio Plus, with or without JBL, is an option on the SE with the CVT |
| XLE, XSE | Entune 3.0 Audio Plus. Premium Audio is an option |

The unit [above](#seen-on-a-real-unit) is an 8-inch Audio, which fits the LE and SE rows. The release came out before the car went on sale, and whether the trims changed after it wasn't checked. It covers the sedan only, not the Hatchback.

## 2021 Corolla

From [T-SB-0025-21](sources.md#bulletins) (Pioneer, May 2021).

| Head unit | Model ID |
|---|---|
| Audio | `19TDT0NA-EAP7` |
| Audio with SiriusXM | `19TDT1NA-EAP7` |
| Audio Plus | `19TDT1NA-EAP8` |
| Premium Audio | `19TDT2NA-EAP7` and `17TMT2NA-DA50` |

Toyota's [2021 connected-services table](sources.md#toyota-pages) gives the sedan's trims:

| Head unit | Standard on | Optional on |
|---|---|---|
| Audio | L, LE, SE, SE Apex Edition, SE Nightshade Edition | |
| Audio Plus | XLE, XSE, XSE Apex Edition | SE (CVT) |
| Premium Audio | | XLE, XSE |

That's 2021 only. The 2020 table lists the tiers without trims.

**Android Auto came with the 2021 cars.** Toyota's [announcement](https://pressroom.toyota.com/2021-toyota-corolla-apex-edition-aims-for-the-curves-in-bold-style/) of the 2021 Corolla, from July 2020, says: "All models gain Android Auto compatibility, joining the Apple CarPlay and Amazon Alexa compatibility that were already standard on the 2020 model" ([sources](sources.md#toyota-pages)). So a 2020 Corolla's unit left the factory without it. Nothing read here offers it to the 2020 `17…` units, and the notes for their 1010 update don't mention it ([updates](updates.md#the-corollas-own-file)).

## Corolla Hatchback

2019, from [T-SB-0071-20 Rev1](sources.md#bulletins):

| Head unit | Model ID | Notes |
|---|---|---|
| Audio | `17TDT0NA-EA22` | single mic |
| Audio | `17TDT0NA-EA72` | array mic |
| Audio Plus | `17TDT1NA-EA12` | USA, single mic |
| Audio Plus | `17TDT1NA-EA72` | USA, array mic |
| Premium Audio | `17TDT2NA-EA22` | USA, single mic |
| Premium Audio | `17TDT2NA-EA72` | USA, array mic |
| Premium Audio | `17TMT2NA-DA02` | the second file |

2020–2021, from [T-SB-0025-21](sources.md#bulletins):

| Head unit | Model ID |
|---|---|
| Audio | `19TDT0NA-EAP4` |
| Audio with SiriusXM | `19TDT1NA-EAP4` |
| Audio Plus | `19TDT1NA-EAP5` |
| Premium Audio | `19TDT2NA-EAP4` and `17TMT2NA-DA50` |

## 2019 RAV4

From [T-SB-0071-20 Rev1](sources.md#bulletins), Audio only:

| Model ID | Notes |
|---|---|
| `17TDT0NA-EA06` | 8-inch, without DCM |
| `17TDT0NA-EA16` | 7-inch, without DCM |
| `17TDT0NA-EA26` | 8-inch, with DCM |
| `17TDT0NA-EA36` | 7-inch, with DCM |

## Other models

Read on 25 Nov 2026 from the bulletins' own tables. Those tables merge cells down the page, so each one was read off an image of the page and the file names checked against the PDF's text. A Model ID is the part of the file name before the underscore.

### Pioneer, the `17…` units

From [T-SB-0071-20 Rev1](sources.md#bulletins). Audio files end `_1010`, Audio Plus and Premium Audio files `_1101`.

| Model | Years | Head unit | Model ID | Notes |
|---|---|---|---|---|
| Avalon, Avalon HV | 2019–2020 | Audio Plus | `17TDT1NA-EA04` | hybrid |
| | | Audio Plus | `17TDT1NA-EA14` | gas |
| | | Premium Audio | `17TDT2NA-EA04` | "HV" in the bulletin |
| | | Premium Audio | `17TDT2NA-EA14` | also "HV" in the bulletin |
| | | Premium Audio | `17TMT2NA-DA01` | the second file |
| Sienna | 2018–2020 | Audio | `17TDT0NA-EA0C` | with DCM |
| | | Audio | `17TDT0NA-EA2C` | without DCM |
| Camry, Camry HV | 2018–2019 | Audio | `17TDT0NA-EA0D` | with DCM |
| | | Audio | `17TDT0NA-EA4D` | without DCM |
| C-HR | 2019 | Audio | `17TDT0NA-EA07` | |
| | | Audio Plus | `17TDT1NA-EA07` | |
| | | Premium Audio | `17TDT2NA-EA07` and `17TMT2NA-DA01` | two files |
| Prius | 2020 | Audio | `17TDT0NA-EAA0` | |

The first Pioneer bulletins gave the 2018 Camry's Audio unit a different ID, `17TDT0NA-EA00` ([updates](updates.md#inside-one-update-file)).

### Pioneer, the `19…` units

From [T-SB-0025-21](sources.md#bulletins). Every file ends `_1785`. Premium Audio units also take `17TMT2NA-DA50_0041`.

| Model | Years | Audio | Audio with SiriusXM | Audio Plus | Premium Audio |
|---|---|---|---|---|---|
| 4Runner | 2020–2021 | `19TDT0NA-EA0E` | `19TDT1NA-EA0E` | | |
| Avalon, Avalon HV | 2021 | | | `19TDT1NA-EAPC` | `19TDT2NA-EAPA` |
| C-HR | 2020–2021 | `19TDT0NA-EA0R` | `19TDT1NA-EA0S`, `19TDT1NA-EA0R` | | |
| Camry, Camry HV | 2020 | `19TDT0NA-EA0P` | `19TDT1NA-EA0P` | | |
| Camry, Camry HV | 2021 | `19TDT0NA-EAPC` | `19TDT1NA-EAPG` | | |
| Highlander, Highlander HV | 2020–2021 | `19TDT0NA-EA09` | `19TDT1NA-EA09` | | |
| Prius | 2021 | `19TDT0NA-EAPC` | `19TDT1NA-EAPG` | | |
| RAV4, RAV4 HV | 2020–2021 | `19TDT0NA-EAP1` | `19TDT1NA-EAP1` | | |
| RAV4 Prime | 2021 | `19TDT0NA-EAPA` | `19TDT1NA-EAPA` | | |
| Tacoma | 2020–2021 | `19TDT0NA-EA0B`, `19TDT1NA-EAPE` | `19TDT1NA-EA1B` | | `19TDT2NA-EA0B`; with JBL, `19TDT2NA-EA1B` |
| Tundra | 2020–2021 | `19TDT0NA-EA0F` | `19TDT1NA-EA0F` | | |

The Tacoma's second Audio file is printed as `19TDT1NA-EAPE`, in the Audio row. The 2021 Camry and the 2021 Prius share their IDs.

### Panasonic, 2020 to 2022

From [T-SB-0043-21 Rev1](sources.md#bulletins). Every file ends `_0066`. The years are from the bulletin's applicability box.

| Model | Years | Head unit | DCU | MEU |
|---|---|---|---|---|
| 4Runner | 2020–2022 | Audio Plus | `17TDT1NA-DA30` | |
| | | Premium Audio | `17TDT2NA-DA30` | `17TMT2NA-DA50` |
| Camry, Camry HV | 2020–2022 | Audio Plus | `17TDT1NA-DA30`, `17TDT1NA-DA35` | |
| | | Premium Audio | `17TDT2NA-DA30`, `17TDT2NA-DA35` | `17TMT2NA-DA50` |
| Highlander, Highlander HV | 2020–2022 | Premium Audio, 12.3-inch screen | `17TDTENA-DA30` | `17TMTENA-DA50` |
| Sequoia | 2020–2022 | Audio Plus | `17TDT1NA-DA30` | |
| | | Premium Audio | `17TDT2NA-DA30` | `17TMT2NA-DA50` |
| Tundra | 2020–2021 | Premium Audio | `17TDT2NA-DA30` | `17TMT2NA-DA50` |
| Venza HV | 2021–2022 | Premium Audio, 12.3-inch screen | `17TDTENA-DA50` | `17TMTENA-DA53` |
| Sienna HV | 2021–2022 | Premium Audio | `17TDT2NA-DA55` | `17TMT2NA-DA50` |

One ID serves several models here: `17TDT1NA-DA30` is the Audio Plus unit in the 4Runner, the Camry and the Sequoia.

### Panasonic, 2018 to 2020

From [T-SB-0053-21](sources.md#bulletins), for the 2018–2019 Camry and Camry HV and the 2018–2020 Sienna.

| Model | Head unit | DCU | MEU |
|---|---|---|---|
| Camry, Camry HV | Entune 3.0 Audio Plus | `17TDT1NA-DA01_0055` | |
| Camry, Camry HV, Sienna | Entune 3.0 Premium Audio | `17TDT2NA-DA01_0055` | `17TMT2NA-DA01_0035`, `17TMT2NA-DA02_0055` |

### Denso-Ten

From [T-SB-0146-19 Rev2](sources.md#bulletins), for 2020–2021 cars.

| Model | Head unit | File |
|---|---|---|
| Tundra, RAV4, RAV4 HV, Highlander, Highlander HV | Audio Plus | `17TDT1NA-CA31_1256.kwi` |
| RAV4, RAV4 HV, Highlander, Highlander HV | Premium Audio | `17TDT2NA-CA31_1256.kwi` |

### What the tables show

- **One model can have three makers.** The 2020 Tundra's Audio unit is Pioneer's, its Audio Plus unit is Denso-Ten's, and its Premium Audio unit is Panasonic's.
- **Audio is always Pioneer** in these bulletins. Audio Plus and Premium Audio are Pioneer's in some cars (Avalon, C-HR, the Corollas) and Panasonic's or Denso-Ten's in others.
- More bulletins exist than were opened. They're listed in [sources](sources.md#the-flat-file-sweep).

### If your Model ID isn't here

The tables cover the bulletins opened for these notes, so a missing ID doesn't mean anything is wrong with your unit.

- **It may be in a bulletin nobody opened yet.** The ones found but not read are listed in [sources](sources.md#the-flat-file-sweep).
- **The owner portal is the other way to look.** It takes a VIN and shows any update for that car, and an update file's name starts with its Model ID ([updates](updates.md#the-owner-portal)). Leave the VIN out of anything you post.
- **Lexus and cars sold outside the US aren't in the tables.** They come from US Toyota bulletins only.
- **Post what your screen shows.** A Model IDs post in [Discussions](https://github.com/CassieFox23/entune3-headunits/discussions) adds a row under [Seen on real cars](#seen-on-real-cars), even when the ID is already in a table.

## Seen on real cars

The tables above are what Toyota's bulletins say. This one is for units a person has read off a real car's own screens, so each row is a reading. New rows come from Model IDs posts in [Discussions](https://github.com/CassieFox23/entune3-headunits/discussions). A row from a post links to the post and names nobody. Every row matches a bulletin's table unless it's also listed under the next heading.

| Car | Sold in | Model ID | Software | Parts No. | Built with this unit? | Read |
|---|---|---|---|---|---|---|
| 2020 Corolla | United States, by its owner's word | `17TDT0NA-EA12` (Audio) | `1005`, then `1010` after an update | `86140-12350` | yes, by its owner's word | 24 Nov 2026, by the repo's owner ([more](#seen-on-a-real-unit)) |

### Screen readings that don't match a bulletin

None so far. A reading goes here when a car's screen shows a Model ID that the bulletins give to another model or tier, or don't list at all. One mismatch of another kind is already on record: an update file the owner portal gave for a Corolla carried a Camry's Model ID ([DISCLAIMER](../DISCLAIMER.md#it-might-be-wrong)).

## FCC IDs

A head unit with Bluetooth or Wi-Fi needs an FCC ID, and the filing behind one is public: test reports, a label, and photos of the outside and the circuit board. Here are four of Pioneer's filings for Toyota units, read on [fccid.io](sources.md#fcc-filings), a mirror of the FCC's records. Pioneer has others that weren't opened:

| FCC ID | Application date | Pioneer's name for it | On the label exhibit |
|---|---|---|---|
| `AJDK099` | 18 Oct 2016 | D171G5 | `PVH-2378ZT`, Toyota part `86140-33660` |
| `AJDK101` | 8 Feb 2017 | D172 | `AVH-4278ZTS2`, Toyota part `86140-08140` |
| `AJDK102` | 3 Aug 2017 | D172G | `AVH-4888ZT`, Toyota part `86140-07150` |
| `AJDK104` | 18 Sep 2017 | D172G5 | `AVH-2298ZT`, Toyota part `86140-12170` |

Each label reads "MAIN UNIT PIONEER", then that name and the FCC ID. Which cars those four part numbers went into wasn't looked up, and whether all four are Entune 3.0 units isn't known.

Pioneer's filings say the unit is "installed in motor vehicle", so its FCC statement is printed in the car's owner's manual instead of a manual of its own. One Corolla owner's manual, [OM12K77U](sources.md#toyota-pages), has it. The Certification box in its Entune audio chapter (printed page 332, page 334 of the PDF) reads:

> FCC ID: AJDK101, AJDK102

That manual covers the sedan with the 1.8 L and 2.0 L engines and all three Entune tiers. Its PDF was made on 26 March 2019, which fits the 2020 model, but no model year was found on the pages read.

So a Corolla that manual covers has one of those two units. The manual doesn't say which tier gets which, and neither label exhibit shows the Audio unit's part number, `86140-12350` ([above](#seen-on-a-real-unit)).

The printed manual in that same car is a different one, OM12L73U. A search on 24 Nov 2026 didn't find it online. Its Toyota Entune chapter (chapter 9, page 220) has a Certification box too, but for another part. It reads `FCC ID: LHJ-TVN`, which fccid.io lists as a Continental module with multi-band LTE and WCDMA. So that box is for the cellular module (DCM), not the head unit. The head unit's own box in that manual hasn't been found yet. Page 219 of the same chapter, under "Vehicles with DCM", says the product contains free and open source software and gives `https://www.toyota.com/opensource/dcm` for its licence information and source. On 25 Nov 2026 that address answered 404, and the Internet Archive had no working copy of it: its captures, from November 2022 on, are redirects and a 404.

Panasonic's units are filed differently. A 2018 multimedia manual, [OM52L19U](sources.md#toyota-pages), prints `FCC ID: ACJ932YEAP01A727`. fccid.io lists that as a "Bluetooth Module Assy" from Panasonic Corporation of North America, filed in 2013. So it's a radio module's ID, not a whole head unit's. Which car that manual is for wasn't read.

### Which one the Audio unit is

`AJDK102`, going by the labels on two used `86140-12350` units sold online. Neither is the car's own unit, whose label is behind the dash. Both labels read the same:

| On the label | Reads |
|---|---|
| Toyota part | `86140-12350` |
| Pioneer model | `AVH-3198ZT` |
| Pioneer's name | `D172G` |
| FCC ID | `AJDK102` |

One is the last photo of an [AH Parts listing](sources.md#parts-for-sale), the other a photo on a [CD4Car listing](sources.md#parts-for-sale), watermarked "Original Car Audio". The AH Parts listing's title gives `86140-02A50`, but its label photo shows `86140-12350`. The photos aren't in this repo.

fccid.io lists only 2402–2480 MHz, the Bluetooth band, for `AJDK101`. For `AJDK102` it also lists 2412–2462 MHz, the 2.4 GHz Wi-Fi channels. So the Audio unit's filing covers Wi-Fi, and the 2020 Corolla's own unit has a Wi-Fi option in Setup ([above](#seen-on-a-real-unit)), which fits. What that Wi-Fi is used for wasn't checked. Which tier `AJDK101` went into isn't known.

### What the test reports say

UL Japan wrote the test reports. None of the seven for `AJDK099`, `AJDK101`, `AJDK102` and `AJDK104` names the radio module or its maker. The ones for `AJDK099`, `AJDK102` and `AJDK104` call it only "(Module)" or "RF module", and `AJDK101`'s doesn't mention a module. The two Corolla IDs side by side:

| | `AJDK101` (D172) | `AJDK102` (D172G) |
|---|---|---|
| Report issued | 8 Feb 2017 | 25 Jul 2017 |
| Radios tested | Bluetooth | Bluetooth, and Wi-Fi (802.11b, g and n) at 2.4 GHz |
| Country of mass production | USA | Mexico |
| Also on the test bench | steering switch, microphone, rear camera, USB stick, four speakers, front panel | steering switch, microphone, rear camera, USB stick, four speakers, a Pioneer display, a Denso air-con ECU, a GPS antenna (Aisin `86860-71011`) and an XM antenna |

The radio runs off 3.3 V and 1.8 V in both, through a U.FL antenna connector. The software the lab used to set transmit power was `B080` for Bluetooth in both, and `A115` for Wi-Fi in `AJDK102`.

### What the board photos show

The internal photos for [`AJDK101`](https://fccid.io/AJDK101/Internal-Photos/Internal-photos-3278838) and [`AJDK102`](https://fccid.io/AJDK102/Internal-Photos/04-Short-Term-Confidential-Internal-Photo-3495380) show main boards that look alike: one large processor, memory chips beside it, and a shielded radio module at one edge. The `AJDK102` board has three coloured connectors where the `AJDK101` board has one. The photos inside the exhibits are 797 by 531 and 1280 by 853 pixels ([sources](sources.md#fcc-filings)).

The close-ups show the processor's lid. For `AJDK101` and `AJDK102` it was read from the photos' own image files inside the exhibits. `AJDK099` and `AJDK104` store their photos as thin strips, so theirs were read from the pages rendered at 600 dpi.

| FCC ID | Pioneer's name | Processor lid reads |
|---|---|---|
| `AJDK099` | D171G5 | too blurry to read |
| `AJDK101` | D172 | `7794` on the first line; the rest is too blurry |
| `AJDK102` | D172G | `7794`, `0B43`, then `6A42` or `6442` (two readings of the third line's second character; the first two lines read the same both times) |
| `AJDK104` | D172G5 | `7794`, `0B43`, `6493` |

`7794` is the number in the R-Car E2's part name, R8A7794 ([chips](chips.md#which-chip)). The lid prints no "R8A" and no maker's name, so it's a match on four digits, not a full marking. If it holds, these are E2 boards, and of the four boards in Pioneer's source release only Dione uses an E2 ([software](software.md#which-board-is-the-corollas-audio-unit)). These are the units Pioneer sent to the lab in 2016 and 2017, not the car's own.

The same close-ups of `AJDK099`, `AJDK102` and `AJDK104` show an SK hynix `H5TQ4G63CFR`, which the distributor LCSC lists as a 4 Gbit DDR3 chip, and a Toshiba e-MMC whose number starts `THGBMHG6C1LBA`. LCSC lists the `THGBMHG6C1LBAIL` version as 8 GB; the end of the number isn't clear in every photo ([sources](sources.md#parts-for-sale)). The radio module's lid has no model name, only a logo and codes like `D635`.

Pioneer's 2020 filings [`AJDK114`](https://fccid.io/AJDK114) (Pioneer's name SA211) and [`AJDK115`](https://fccid.io/AJDK115) (SN211), each a "Car Audio with Bluetooth/WLAN", are a different design. Their exhibits use the same board photos. The processor's lid shows Telechips' name, with the part number hidden under a pen mark. The radio module is labelled `Model: LBEE6ZZ1CL` and `FCC ID: VPYLB1CL`, which fccid.io lists as a Murata Manufacturing communication module, and the chip under its shield is printed `88W8887`. Which cars these two went into wasn't looked up ([sources](sources.md#fcc-filings)).

## Every identifier, side by side

One row for each unit these notes can name, with each kind of identifier in its own column. Nothing here is new: every cell is told elsewhere on this page, and the last column says where. A dash means this page doesn't have it.

| Unit | Model ID | Toyota part | Maker's model and name | FCC ID | Processor | Told in |
|---|---|---|---|---|---|---|
| The 2020 Corolla's Audio unit (8-inch, with DCM) | `17TDT0NA-EA12`, on the car's screen | `86140-12350`, on the car's screen | Pioneer `AVH-3198ZT`, D172G, on the labels of two used units with that part number, not on the car's own | `AJDK102`, on those two labels | probably an R-Car E2 (worked out) | [the car](#seen-on-a-real-unit), [the labels](#which-one-the-audio-unit-is), [the board](software.md#which-board-is-the-corollas-audio-unit) |
| The unit on `AJDK102`'s own label exhibit | – | `86140-07150` | Pioneer `AVH-4888ZT`, D172G | `AJDK102` | lid reads `7794` | [FCC IDs](#fcc-ids), [board photos](#what-the-board-photos-show) |
| The unit on `AJDK101`'s label exhibit | – | `86140-08140` | Pioneer `AVH-4278ZTS2`, D172 | `AJDK101` | lid's first line reads `7794` | [FCC IDs](#fcc-ids), [board photos](#what-the-board-photos-show) |
| The unit on `AJDK099`'s label exhibit | – | `86140-33660` | Pioneer `PVH-2378ZT`, D171G5 | `AJDK099` | lid too blurry to read | [FCC IDs](#fcc-ids), [board photos](#what-the-board-photos-show) |
| The unit on `AJDK104`'s label exhibit | – | `86140-12170` | Pioneer `AVH-2298ZT`, D172G5 | `AJDK104` | lid reads `7794` | [FCC IDs](#fcc-ids), [board photos](#what-the-board-photos-show) |
| Pioneer's two 2020 filings | – | – | Pioneer SA211 and SN211 | `AJDK114`, `AJDK115` | Telechips' name on the lid, part number hidden | [board photos](#what-the-board-photos-show) |
| Units in the Panasonic-titled bulletins | [the 2020 to 2022 table](#panasonic-2020-to-2022) and [the 2018 to 2020 one](#panasonic-2018-to-2020) | – | – | – for a whole unit. One 2018 manual, for a car that wasn't read, prints `ACJ932YEAP01A727`, which fccid.io lists as a Bluetooth module (secondhand) | – | [FCC IDs](#fcc-ids) |
| Units in the Denso-Ten-titled bulletin | [its table](#denso-ten) | – | – | – | – | [Denso-Ten](#denso-ten) |

Three things the table shows:

- **`AJDK102` covers two Toyota part numbers:** `86140-07150` on the filing's own label exhibit, and `86140-12350` on the two used units.
- **The link from the car to `AJDK102` is worked out.** The Pioneer model, Pioneer's name and the FCC ID in the first row are from two used units' labels, tied to the car by its Parts No. The car's own label is behind the dash.
- **Most cells are empty.** For the four label-exhibit rows, which cars those parts went into wasn't looked up, and whether all four are Entune 3.0 units isn't known. Which cars the 2020 filings' units went into wasn't looked up either. This page has no part number, and no whole-unit FCC ID, for a unit from the Panasonic or Denso-Ten bulletins.

## Telling them apart by eye

[Wikipedia's Entune page](sources.md#other-pages) has this table for the three Entune 3.0 tiers:

| | Audio | Audio Plus | Premium Audio |
|---|---|---|---|
| What you can see | no CD player | CD player, no MAP button | CD player and MAP button |
| Built by | Pioneer | Panasonic | Panasonic |
| Built-in cellular (DCM) | no | yes | yes |

That table matches the Camry bulletins. It doesn't match the Corolla: Corolla Audio units come with or without DCM, all three Corolla tiers are Pioneer, and the 2020 Corolla Audio unit [above](#seen-on-a-real-unit) has a MAP button. The Software Update screen is the reliable way.

## How each part is known

The grades are the four that [sources](sources.md) defines. A part that mixes two has a row for each.

| Part of this page | Grade | Rests on |
|---|---|---|
| The steps to read the Model ID | Read in a document | T-SB-0071-20 Rev1 |
| What the 2020 Corolla's own screens show | Seen on a real unit | the repo's owner's car, 24 and 25 Nov 2026 |
| The tier table and every Model ID table | Read in a document | the bulletin named above each table |
| What DCU and MEU stand for | Read in a document | Keen Security Lab's write-up of its own teardown of a related Lexus unit; the bulletins don't spell the letters out |
| What the `17` stands for | Worked out | an advisory's wording, Pioneer's FCC names and a kernel option; nothing read says it outright |
| Which letters go with which maker | Worked out | a pattern across the bulletins' titles; Toyota doesn't state it |
| That a 2020 Corolla's unit is Pioneer-built | Worked out | the bulletin's title |
| Which trim got which tier | Read in a document | Toyota's 2018 press release for the 2020 car, and its connected-services table for 2021 |
| That Android Auto came with the 2021 cars | Read in a document | Toyota's July 2020 announcement |
| Which maker built which tier, under "What the tables show" | Worked out | the bulletins' titles and their tables |
| The rows under "Seen on real cars" | Seen on a real unit | each row's own reading |
| The FCC ID table, the test reports and the board photos | Read in a document | Pioneer's filings, in the copies fccid.io hosts, and three owner's manuals, one of them read from the owner's photos of its pages |
| The radio bands and the kind of part that fccid.io gives for an FCC ID | Secondhand | fccid.io's own listing; for the two Corolla IDs the test reports say the same |
| The labels on two used `86140-12350` units | Seen on a real unit | two sellers' photos; neither is the car's own unit |
| That the Corolla's Audio unit is `AJDK102` | Worked out | those labels, and the Parts No. on the car's own screen |
| That the processor is an R-Car E2 | Worked out | four digits on a lid in the filings' photos |
| The table under "Every identifier, side by side" | Worked out | lining up cells that the rows above already grade; its last column says where each is told |
| What the memory chips' part numbers mean | Secondhand | a distributor's listing |
| The three-tier table under "Telling them apart by eye" | Secondhand | Wikipedia's Entune page; it doesn't match the Corolla |
