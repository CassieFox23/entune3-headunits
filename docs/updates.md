# Updates

There are two ways to get Toyota's head unit software: the owner portal, which is free, and the dealer system, which takes a login. Either way you get one update file for one head unit. The two Audio files read here carry the bootloader, kernel and system image, but that half of each looks encrypted ([inside one update file](#inside-one-update-file)).

## The owner portal

[toyota.com/firmware-updates](https://www.toyota.com/firmware-updates), read 24 Nov 2026:

- You type in your VIN, and it shows any update for that car.
- The download goes onto a USB flash drive. Toyota's [download guide](https://www.toyota.com/content/dam/sdp/toyota/assets/ToyotaSDPUserGuide.pdf) says the drive has to be **blank** and **2 GB or larger**.
- It's only for vehicles made for the continental US, Alaska and Hawaii.
- Navigation map updates aren't on it. Toyota sends those to dealers.
- After the download, the site gives the steps for installing it in the car.

Whether a given car has anything waiting only shows up once its VIN is entered.

For one 2020 Corolla on 24 Nov 2026, the page named the car at the top ("2020 COROLLA", "Multimedia Unit Type : Without Navigation"), asked for "a blank USB 2.0 flash drive with a minimum storage capacity of 2 GB", and offered two boxes, each with a Get Updates link:

- "7-in Screen w/Service Connect | 8-in Screen w/ Service Connect | 7-in Screen w/o Service Connect | 8-in Screen w/o Service Connect"
- "Audio Plus"

The first box's four screens line up with the four 2020 Corolla Audio Model IDs in the bulletins (7-inch and 8-inch, with and without DCM; see [identify](identify.md#2020-corolla)). Its Get Updates link then asks you to "Choose Your ModelID" from those same four: `17TDT0NA-EA02`, `EA12`, `EA52` and `EA62`. So the Model ID off the Software Update screen is what you pick here.

## The dealer route

The bulletins say their update files can be downloaded by clicking the file names in their tables. In the PDFs, those links are relative paths like `/t3Portal/calibration/17TDT0NA-EA62_1010`, with no site name, so they go nowhere from NHTSA's copy. On Toyota's service site the same path answers with a redirect to the login page (checked 25 Nov 2026). Two bulletins for earlier head units, from 2016 and 2017, list `.kwi` files the same way: Panasonic's as `13T…-DA…` ([T-SB-0035-16](sources.md#bulletins)) and Fujitsu Ten's as `15T…-CA…` ([T-SB-0234-17 Rev2](sources.md#bulletins)). A Lexus tech tip goes back further: [L-TT-0168-14](sources.md#bulletins), dated 23 October 2014, is for 2014 CT 200h, GX 460, IS 250 and IS 350 head units that don't recognise an update file downloaded from a bulletin. It says the USB drive should hold a single file ending in `.kwi`, such as `13LHENNA-AB01_1050.kwi`, and that if the download added a timestamp to the front of the name, the timestamp has to be deleted before the drive goes in the car. So the `.kwi` name is older than Entune 3.0, and Lexus units used it too. Whether Entune 3.0 units have the same trouble with a timestamped name wasn't checked. None of the files those bulletins list was fetched. Three `15T…-CA01` files with the same Model IDs as the 2017 bulletin's, at older versions, were read separately ([below](#other-update-files-read)). For the USB drive requirements, the bulletins send you to Toyota's service site, TIS ([techinfo.toyota.com](https://techinfo.toyota.com)): "TIS – Diagnostics – Reprogramming – Reference Documents – Multimedia Software Download Instructions". Getting into TIS, and what it costs, hasn't been checked for this repo.

## The steps in the car

This is the Pioneer procedure in [T-SB-0071-20 Rev1](sources.md#bulletins), shortened. Follow the one the portal or bulletin gives you for your unit.

1. Start the engine.
2. **Menu** → **Setup** → **General** → **Software Update**.
3. Write down the Model ID and check the version (see [identify](identify.md)).
4. Plug in the USB drive.
5. Check that the new version shows on the Software Update screen, then select **Update Software** → **OK** → **Agree** → **Yes**.
6. The install takes about 10 minutes. Leave the engine on and the drive in.
7. When it says "The software is ready for updating", turn the car off, then back on to finish.
8. Once it's done, pull the drive and check the version again.

The Panasonic bulletin [T-SB-0046-20](sources.md#bulletins) adds a step first: turn **Automatic Update Check** off under Software Update Setting, then restart the car.

## Warnings in the bulletins

- "Failure to follow the procedure exactly as written may cause damage to the head unit." That's [T-SB-0044-20](sources.md#bulletins), the Pioneer "Phase 3" update, which it calls a full reformat. It's the one that added Apple CarPlay and Amazon Alexa to 2018 Camry and Sienna units.
- The same bulletin says every file from the zip has to sit at the **root** of the USB drive, "otherwise damage to the head unit will occur".
- Don't turn the car off or pull the drive while it's updating. T-SB-0044-20 also says to leave the ignition off for **at least 60 seconds** at one point, and that turning it on sooner "may result in damage to the head unit".

## The `.kwi` files

Update files are named `<Model ID>_<version>.kwi`. The versions in the file names line up with the bulletin text: T-SB-0071-20 is for Audio units on version 1009 or earlier, and its Audio files end in `_1010`.

Not every Toyota head unit takes a `.kwi`. [T-SB-0041-23](sources.md#bulletins), dated 30 June 2023, is a Denso-Ten update for some 2023 GR Corolla, Prius, Prius Prime, RAV4, RAV4 HV, RAV4 Prime and Venza HV units, and its update files are zips with names like `rb_update_2023_PRIUS_NP_HU_C_01586.zip`. It says to copy the zip onto a blank USB drive without unzipping it, and the install won't start if two files beginning `rb_update` sit on the same drive. The drive has to be 4 to 32 GB, USB 2.0 or newer, and FAT32, where Toyota's owner-portal guide asks for 2 GB or more ([the owner portal](#the-owner-portal)). The bulletin doesn't name the multimedia system, and none of its zips was downloaded. So what's inside them, and whether other newer models also moved off `.kwi`, wasn't checked.

No public write-up on the format turned up. One GitHub project, [CD-I_ADPCM_audio_codec_KIWI_122](https://github.com/profi-max/CD-I_ADPCM_audio_codec_KIWI_122), plays sound from a `VOICEDAT.KWI` Toyota navigation file. That's navigation data, and it may have nothing to do with these update files.

### The header, byte by byte

The first 658 bytes of the Corolla file are a readable header; everything after is the encrypted payload. Fields are big-endian, and every string is stored as a 4-byte big-endian length followed by that many bytes of text. The offsets below are for `17TDT0NA-EA12_1010.kwi`; the Camry file ([below](#inside-one-update-file)) has the same shape with its own values and a longer header (ending at `0x304`).

Top of the header:

| Offset | Bytes | Value | Meaning |
|---|---|---|---|
| `0x00` | `00 00 02 92` | 658 | header length (the payload starts here) |
| `0x04` | `11 1d ff a2` | 287,178,658 | end of the system section; here that's the whole file (658 + 287,178,000) |
| `0x08` | len 13 + text | `17TDT0NA-EA12` | Model ID |
| `0x19` | `00 00 00 01` | 1 | purpose not established |
| `0x1D` | `00 00 00 21` | 33 | purpose not established |
| `0x21` | len 13 + text | `17TDT0NA-EA12` | Model ID again |
| `0x32` | len 5 + text | `Audio` | unit type |
| `0x3B` | len 7 + text | `program` | payload kind |
| `0x46` | `00 00 00 01` | 1 | purpose not established |
| `0x4A` | `00 00 03 f2` | 1010 | version this installs |
| `0x4E` | `11 1d fd 10` | 287,178,000 | payload length |
| `0x52` | `00 00 02 92` | 658 | payload offset (equals the header length) |
| `0x56` | `00 00 00 01` | 1 | purpose not established |
| `0x5A` | len 36 + text | `Audio : Improved operation stability` | release note 1 |
| `0x82` | len 17 + text | `Various bug fixes` | release note 2 |

Then an index into the part records:

- `0x97`: `00 00 00 05`, five components, followed by five 4-byte offsets: `0xAF`, `0xDC`, `0x10A`, `0x137`, `0x166`. Each points at one part's record.

Each part record is, in order: a name string, then `Audio`, then `update`, then a 4-byte size, then a version string.

| Record at | Part | Size | Size (hex) | Version |
|---|---|---|---|---|
| `0xAF` | `KERNEL` | 3,658,546 | `00 37 d3 32` | `01202300` |
| `0xDC` | `RAMDISK` | 10,432,214 | `00 9f 2e d6` | `01202300` |
| `0x10A` | `SYSTEM` | 469,762,560 | `1c 00 02 00` | `01202300` |
| `0x137` | `SNAPSHOT` | 149,713,408 | `08 ec 72 00` | `01202300` |
| `0x166` | `UBOOT` | 651,776 | `00 09 f2 00` | `01000200` |

The readable fields run out at `0x192`. From `0x192` to `0x291` are 256 bytes that don't decode as anything here. That's the right size for an RSA-2048 signature, but it's unproven. At `0x292` (658) the encrypted payload begins and stays high-entropy to the end of the file ([what the encryption protects](#what-the-encryption-protects)). It opens on `8c 0a` with none of the usual compression or container magics: no gzip (`1f 8b`), xz (`fd 37 7a 58 5a`), zstd (`28 b5 2f fd`), bzip2 (`BZh`) or LZF (`ZV`). A bare compressed stream almost always carries one up front. The file also ends on random bytes with no trailer: the 658-byte header plus the 287,178,000-byte payload account for every byte of the 287,178,658-byte file, so nothing is appended. If there is a signature or checksum, it is the 256-byte block up front, not at the end.

The five part sizes add up to 634,218,504 bytes, more than twice the 287,178,000-byte payload. So the sizes are the unpacked sizes and the payload holds them compressed, encrypted, or both. That's the same conclusion as the Camry file. A loader would usually turn this into a flash write in four steps: read the index, cut each part's slice out of the payload by size, decrypt, write it to its partition. That's the usual pattern for a layout like this, but it's inferred; nothing here shows the unit's own code doing it.

### Inside one update file

On 24 Nov 2026 the owner portal offered this file, `17TDT0NA-EA00_1030.kwi` (815,569,988 bytes), for a 2020 Corolla whose unit was a `17TDT0NA-EA12` on version 1005. It was read here without being run or installed, with `xxd`, `binwalk` 3.1.0 (signature scan only) and a short entropy script. It wasn't checked against a checksum, and it isn't in this repo.

**It may not be the Corolla's file.** Its Model ID is `17TDT0NA-EA00`, not the car's `EA12`. In Toyota's bulletins, `EA00` is the **2018 Camry's** Entune 3.0 Audio unit: [T-SB-0274-17](sources.md#bulletins) (`_1021`), [T-SB-0052-18](sources.md#bulletins) (`_1022`), and the Phase 3 zip `17TDT0NA-EA00_1990.zip` in T-SB-0055-19 and T-SB-0044-20. T-SB-0044-20 also lists 1030 among the versions those Camry and Sienna units ran before Phase 3. That first lookup also named a 2020 Corolla at the top, but showed a single box, "Audio", where a second lookup of the same car the same night showed the two boxes above. Why the first one gave a Camry file isn't known. Version numbers also aren't one sequence across units: this 1030 is older than the Camry's Phase 3 version 1990.

**A plain header.** The first 516 bytes are readable. Strings carry their length in front (4 bytes, big-endian). The header holds:

- the Model ID `17TDT0NA-EA00`, twice
- the version, 1030, as a number
- `Audio` and `program`
- a release note, `Radio : Improved product appeal`
- the prompt `Dealership Update Agree to continue:`
- a table of seven parts:

| Part | Version | Number after it (looks like a size) |
|---|---|---|
| `KERNEL` | `01001000` | 3,658,242 |
| `RAMDISK` | `01001000` | 10,150,548 |
| `SYSTEM` | `01001000` | 469,762,560 |
| `SNAPSHOT` | `01001000` | 140,050,944 |
| `UBOOT` | `01000200` | 651,776 |
| `PMCSVP` | `20161017` | 2,741,373 |
| `EXTVDATA` | `01308000` | 541,031,991 |

A U-Boot bootloader, a kernel, a ramdisk and a system image is the usual layout for embedded Linux. Android devices use the same pieces, so this doesn't settle [AGL or Android](software.md). `SNAPSHOT` is most likely a quick-boot image: Keen Security Lab found "a snapshot image of Linux system that is used to enable quick boot" beside the kernel and ramdisk on a 2017 Lexus unit ([software](software.md#inside-a-related-unit)). That's a different unit, so it's a likely match, not a checked one. Pioneer's own source release says what kind of thing it is: its `snapshot-module` is quick-boot code from Ubiquitous Corp., with a tool that keeps snapshot images in numbered banks ([software](software.md#quick-boot-what-snapshot-is)). What `PMCSVP` is isn't known.

**Section one: the system parts, unreadable.** Two numbers in the header fix where this section ends: `0x105bbdd4` is its end, and `0x105bbad0` looks like the payload's length. They differ by `0x304` (772), so the payload seems to start at byte `0x304`, and that is the header's length. (The first reading of this page took these two for the two numbers at the very top of the header. [The Corolla's file](#the-corollas-own-file) corrects that: the top two are the header's length and the section's end, so `0x105bbad0` is a separate payload-length field, like the one at `0x4E` in the Corolla file's header. Where the Camry header holds each of these numbers wasn't re-checked.) That leaves 256 bytes between the end of the readable header (`0x204`) and `0x304`. That's the size of an RSA-2048 signature, but nothing here proves it is one.

From `0x204` to `0x105bbdd4` (about 262 MiB) the bytes look random all the way through:

- Entropy is 7.99997 bits per byte or more in every 16 MiB block, and above 7.99 in every 64 KiB block. There's no padding or header between the parts.
- Chi-square (a test of how evenly the 256 byte values turn up) is between 216 and 290 per 16 MiB block. Random bytes from `/dev/urandom` gave 237–297 in the same script.
- binwalk finds 109 matches across the whole file and none in this section.

That points to encryption, but these tests can't prove it. In a control run on the same machine, gzip, zstd and bzip2 output scored chi-square from about 22,000 to 368,000, far from random. xz output scored 256–293, which looks just like random. What argues against plain xz or LZMA is the missing headers: there's no xz magic, and a raw LZMA1 or LZMA2 decoder (Python's, default settings) rejects the data at both `0x204` and `0x304`. The six system parts' numbers add up to 627,015,443, more than twice this section's size, so if those numbers are sizes, the parts are compressed as well.

**Section two: voice data, readable.** From `0x105bbdd4` to the end (about 516 MiB) is `EXTVDATA`. It starts with the magic `CWYLZXLC`, the name `EXTVDATA`, the version and a table of little-endian offsets. The contents are in the clear: voice-recognition and text-to-speech files with Nuance copyright lines, voice files named after the voices Ava, Chantal and Paulina, `VBT_Grammar.fsth`, small ZIP archives, settings files with paths like `/data/vr/data`, and one self-signed root certificate ("CCTSL Root Authority", Kirkland, Washington, valid 2016–2066) whose owner isn't known. The header's size for `EXTVDATA` leaves 90,169 bytes of the file unaccounted for.

So the voice data can be read straight from the update file. The kernel and system can't be read with these tools, and if they're encrypted, no public key or tool for them turned up.

### The Corolla's own file

Picking `17TDT0NA-EA12` on the portal gave `17TDT0NA-EA12_1010.kwi`, 287,178,658 bytes. That's the same file name T-SB-0071-20 lists for this Model ID. The portal page said:

- the update fixes these on Entune Audio version 1008 or earlier: slow voice recognition, volume not lowered during voice recognition, and audio or CarPlay not resuming after shifting out of reverse
- it sets the Audio version to 1010
- it was released on 31 Aug 2021

Its header has the same layout as the Camry file's, which settles the two numbers at the top. The first is the header's length, counting the 256 unexplained bytes (`0x292` here, `0x304` in the Camry file). The second is the length up to the end of the system section. In this file that's the whole file, 287,178,658 bytes, which also shows the download came through complete.

The release notes read `Audio : Improved operation stability` and `Various bug fixes`. It has five parts and no voice data:

| Part | Version | Number after it (looks like a size) |
|---|---|---|
| `KERNEL` | `01202300` | 3,658,546 |
| `RAMDISK` | `01202300` | 10,432,214 |
| `SYSTEM` | `01202300` | 469,762,560 |
| `SNAPSHOT` | `01202300` | 149,713,408 |
| `UBOOT` | `01000200` | 651,776 |

Past the header it looks as random as the Camry file's system section. Entropy is 7.99992 or more per 16 MiB block and above 7.99 in every 64 KiB block, and chi-square runs 222–319 per 16 MiB block.

Both update files' unreadable parts are exact multiples of 16 bytes: 287,178,000 here (17,948,625 blocks of 16) and 274,447,056 in the Camry file. A cipher that works 16 bytes at a time, such as AES, leaves lengths like that. Two samples aren't proof, and 287,178,000 is also a round thousand, but the Camry number isn't.

Cut into those 16-byte blocks, this file's payload has no block that turns up twice. A cipher that scrambles each block the same way every time (ECB mode) repeats wherever the plain data repeats, and a system image usually has long runs of the same bytes. So this rules out one thing: plain ECB over raw data. A cipher that chains its blocks, a stream or counter-mode cipher, or compression before any of them would all give no repeats, and so would compressed data with no cipher at all (xz output looks random too, above). Chi-square over the whole payload in one go is 255.3, right where random bytes sit.

Those two checks were run on 24 Nov 2026 with a short Python script, reading a copy of the download in a scratch folder. The file's SHA-256 is `ffbe96fc2d0dc8e1bd07ba5065900577c7f43cfa330f472894f03d62929c76ff`.

### What the encryption protects

The lock is on the *update file*. Whether it is also on the running system hasn't been checked on this unit.

Keen Security Lab's teardown of a 2017 Lexus unit found it has no secure boot, and that the system on its eMMC is plain ext4 filesystems ([software](software.md#inside-a-related-unit)). That unit's chip is not the Corolla's probable one. Keen's has two Cortex-A15 cores. The Corolla's Audio unit is probably the Dione board, an R8A7794 with two Cortex-A7 cores ([software](software.md#which-board-is-the-corollas-audio-unit)). Whether the Corolla's unit also has no secure boot hasn't been checked. If it is like Keen's, the encryption guards the copy Toyota hands out, not the software once it's installed, and a hardware dump of the unit's own eMMC or NOR flash would be the way to read it, not decrypting a `.kwi`. Keen desoldered the SPI-NOR and read it with `flashrom`.

One Toyota firmware's obfuscation has been broken in public, but it was a different, weaker thing: a reversible scramble on an ECU calibration file, breakable because equal input blocks gave equal output blocks ([related](related.md#other-toyota-firmware-reverse-engineered)). This file's payload shows none of that (no repeated 16-byte blocks in 287 MB), so that method doesn't apply, and no public tool decrypts a head-unit `.kwi`.

The nearest public account of a Pioneer update format is for an aftermarket unit, and it has the same outline as a `.kwi`: a plain header, 256-byte RSA blocks, then AES-encrypted data ([related](related.md#pioneer-aftermarket-head-units)). That fits the 256 unexplained bytes here being an RSA block. It doesn't show that they are.

### Installing it on a real unit

That file went onto the 2020 Corolla's unit ([identify](identify.md#seen-on-a-real-unit)) on 24 Nov 2026 and took it from 1005 to 1010.

- **The drive.** An 8 GB stick that reports itself as USB 2.0, with one FAT32 partition holding only the `.kwi` file at its root. Toyota's guide asks for a blank drive of 2 GB or more, and the portal for USB 2.0. Neither names a format. FAT32 worked.
- **During.** The screen read "Installing the new software..." and "Please keep the media inserted and do not turn off the engine. Do not connect or disconnect USB devices." A photo taken when the unit's clock read 11:12 shows "Installing 2 of 4". The file's header lists five parts, so how they map to those four steps isn't known.
- **After.** When the unit's clock read 11:20, Software Update showed Current `1010` and New `–`, and Update History listed Audio, `1010`, 11/24/2026.

The copy on the stick was checked against the download before it went to the car: the same SHA-256, and `cmp` found no difference.

## The navigation (MEU) update

A car with navigation has a second unit beside the Audio DCU: the Multimedia Extension Unit (MEU), which holds the map data ([inside a related unit](software.md#inside-a-related-unit)). It has its own `.kwi`, built very differently from the Audio update. The short version is that its payload is only scrambled, with a repeating-key XOR that comes apart in one pass, where the Audio system image does not.

The file read here is `17TMT2NA-DA02_0055.kwi` (368,982,482 bytes), from the owner portal's "With Navigation" page for a 2020 Corolla Premium Audio unit. That page offers two Model IDs, the Audio DCU `17TDT2NA-EA02` and this maps unit `17TMT2NA-DA02` ([identify](identify.md#2020-corolla)), and says this file sets the Navigation version to 1050/1055. It was read without being run or installed, on 25 Nov 2026. It isn't in this repo. SHA-256 `e611076bb414853a70b7a46fb792e63285e13c266d2b2c72f8aa3bc89d2bd742`.

### The MEU header

Same layout as the Audio file ([above](#the-header-byte-by-byte)), shorter at 466 bytes. The readable fields hold the Model ID `17TMT2NA-DA02` twice, `Navigation`, `program`, the version `1055`, two release notes (`Navigation : Improved stability` and `Various bug fixes`), and a single component record (`Navigation`, version `01055`). Then a 256-byte block (`0xd2`–`0x1d1`, signature-sized like the Audio file's), and the payload from `0x1d2` (466).

### Its payload is a repeating-key XOR

The payload opens, in the clear, with an `RPRO` container header: the magic `RPRO`, a version (`0x200`), and a short index. Below that, the rest is **not** strongly encrypted:

- About **41% of its 16-byte blocks are exact repeats** (the Audio payload had none). Two blocks alone each occur more than a million times.
- A period scan (the entropy of `byte[i] ^ byte[i+P]`) dips at **every multiple of 32 bytes** and nowhere else. That's the signature of a 32-byte repeating key.
- About **1,300 block pairs differ in exactly one byte**, where a real block cipher (which avalanches) gives essentially none. So the transform preserves structure; it is not AES or any strong cipher.

Because the payload is full of zero-padding, the keystream shows through wherever the plaintext is zero (that is what those two million-hit blocks are). That makes the key recoverable with no prior knowledge, by taking the most common byte at each position modulo 32. The recovered 32 bytes aren't printed here.

Undoing the XOR with them is self-checking: a region a quarter of the way into the file turns into **97% zero bytes** (entropy 0.35). So the navigation payload is scrambled with a repeating XOR, not encrypted. That's the weakness the Audio file was tested for and did not have ([what the encryption protects](#what-the-encryption-protects)): the Audio system image has no repeated blocks, no period, and no recoverable key.

### Under the XOR: what the data looks like

Stripping the XOR shows the payload's structure but doesn't open it. What the payload holds wasn't settled.

It may be KIWI, a map format for car navigation that Toyota and several navigation makers began developing in 1996. The authors say they made its specification open ([Murata, n.d.](sources.md#other-pages)). The `.kwi` extension is also used for Toyota navigation files in that format: one GitHub project plays sound from a `VOICEDAT.KWI` file in KIWI 1.22 ([above](#the-kwi-files)). But nothing read ties this payload to KIWI. Neither the `RPRO` header nor the index tables below turn up in anything read, and the header calls this file `program`, so whether it holds map data wasn't checked either.

Nothing tried on the data with the XOR undone got anywhere:

- **unblob** 26.6.4, a thorough firmware carver, recognised nothing. It treated the whole 352 MB as one unknown chunk and extracted nothing.
- Six standard decompressors (zlib, raw inflate, gzip, bzip2, xz/lzma and lzma-alone) fail at every module boundary.
- zlib and gzip magic bytes turn up only at random-chance frequency, so there is no embedded standard compression.
- The bulk reads as high-entropy with no plaintext strings.

What is readable is the structure, not the content: the plaintext `RPRO` directory, and index tables of repeated 4-byte record IDs followed by little-endian offsets, with zero-padding between the modules. What the tables index wasn't checked. A catalogue of map tiles would fit that shape, but that's a guess. Reading the contents would be a dedicated reverse-engineering job and a custom parser.

No tool for this file turned up. The club-lexus.ru file archive lists KIWI tools for Lexus owners: a disc unpacker, command-line utilities and a note on how navigation discs are compressed ([sources](sources.md#other-pages)). Downloads there need a registered login, and none were downloaded or tried, so whether they handle this file is unknown.

So the navigation payload has two layers: a repeating-XOR scramble, which is undone here, over a packed container that this page can't identify (it may be KIWI) and doesn't parse.

## Other update files read

Seven more `.kwi` files were read on 25 Nov 2026: their headers and a few measurements, nothing run or installed, and none is in this repo. Where each was downloaded from wasn't recorded for this page. The tests are the ones used above: the header fields, the entropy of the first megabyte of payload (8.000 would be random-looking), the share of repeated 16-byte blocks in the first 8 MB, and the entropy of the payload XORed with itself at a shift. A dip at 32 and its multiples is the sign of a 32-byte repeating key.

### A second navigation file

`17TMT2NA-DA50_0066.kwi` (433,995,218 bytes, SHA-256 `365b4a9859109627836f54f01216f51a9afe82f98f219df33a144c1b288303d3`) has the same shape as the `DA02` file ([above](#the-navigation-meu-update)). The header is 466 bytes, with `Navigation`, `program`, version `01150` and the release notes "Navigation : Improved stability" and "Various bug fixes". The payload opens on `RPRO`. About 23% of the 16-byte blocks in the first 8 MB repeat (22% for `DA02`), and the shifted entropy dips at shifts of 32 and 64 only: 6.70 and 5.62, against 7.91 at the other shifts (`DA02`: 7.73 and 7.68, against 7.97). So it carries the same kind of 32-byte repeating scramble. That it's the same key wasn't tested, and the payload wasn't unscrambled or opened. In both files the number at byte 4 of the header is larger than the file, by 21,088,000 bytes here and 17,943,296 for `DA02`. Why wasn't checked.

### One more `17T` Audio file

`17TDT2NA-EA02_1101.kwi` (294,609,490 bytes, SHA-256 `abe9dba8df1e1f93285a18f92dad42b80dbe661998b6554f14a2aeb4e62ee282`) is the Audio DCU that the portal's "With Navigation" page lists for a 2020 Corolla ([above](#the-navigation-meu-update)). Its header was read in full and measured again on 1 Dec 2026, in an empty scratch folder with a short Python script, and nothing was run or unpacked.

- **Header.** It is 658 bytes, the same layout and length as the `EA12` file's ([the header, byte by byte](#the-header-byte-by-byte)). It holds the Model ID `17TDT2NA-EA02` twice, `Audio`, `program`, the version 1101, a payload of 294,608,832 bytes at offset 658, and the release notes "Audio : Improved operation stability" and "Various bug fixes".
- **Five parts**, with the same names as the `EA12` file's:

| Part | Version | Number after it (looks like a size) |
|---|---|---|
| `KERNEL` | `01203300` | 3,658,546 |
| `RAMDISK` | `01203300` | 10,885,916 |
| `SYSTEM` | `01203300` | 469,762,560 |
| `SNAPSHOT` | `01203300` | 162,525,696 |
| `UBOOT` | `01000200` | 651,776 |

- **Kernel size.** The `KERNEL` number is 3,658,546, the same as the `EA12` file's, though this file is the Premium Audio tier's and its version string differs (`01203300` against `01202300`). So a second Corolla tier's file sits the same 512 bytes from the kernel Pioneer built for Dione ([software](software.md#which-board-is-the-corollas-audio-unit)). Whether both tiers run the same kernel build isn't checked.
- **Sizes.** The number at byte 4 of the header equals the file's size, so the header and payload account for every byte. The payload is a multiple of 16 bytes (18,413,052 blocks of 16). The five part numbers add up to 647,484,494, about 2.2 times the payload, as in the `EA12` file.
- **Measurements**, on the first 1 MiB of payload, or the first 8 MiB for the block count. Entropy is 7.9998 bits per byte. None of the 524,288 blocks of 16 bytes repeats an earlier one. The payload XORed with itself at every shift from 1 to 128 stays at 7.9998 or 7.9999, with no dip at 32 or 64. So nothing here suggests a repeating key, and this file looks as locked as the other Audio files.
- **Start of payload.** It begins on the same 32 bytes as the `EA12`, `EAP8` and `EAP7` files (compared by hash on 1 Dec 2026, not printed here).

Not checked: the file against a checksum, and where it was downloaded from.

### Two newer Audio files

`19TDT1NA-EAP8_1790.kwi` (306,460,125 bytes, SHA-256 `957c13ae1e99b6ac4e7a94355d7adb4e6335478df029b8eda6bddb59cc7fa017`) and `19TDT2NA-EAP7_1790.kwi` (300,804,701 bytes, SHA-256 `c56b9cc2a942ba614a2084333e5d9acac9f5bfa9cb53bfa17060ae96efe566c3`) carry Pioneer's `EA…` letters. Both have a 653-byte header (the `17T` files' was 658), the release notes "Audio : Improved product appeal" and "Various bug fixes", and the same five parts, `KERNEL`, `RAMDISK`, `SYSTEM`, `SNAPSHOT` and `UBOOT`. Their versions are `03016700`, with `01000300` for `UBOOT` (the Corolla file's were `01202300` and `01000200`). The payload entropy is 8.000, no 16-byte block repeats and nothing dips at any shift, the same as the Audio files above, so nothing here suggests these are any less locked.

All four Audio files read (`17TDT0NA-EA12`, `17TDT2NA-EA02`, `19TDT1NA-EAP8` and `19TDT2NA-EAP7`) begin their payload with the same 32 bytes. Why isn't known. A shared header block, or the same key and starting value, would both fit, and neither was tested.

### Three older Denso-Ten-pattern files

`15TBDANA-CA01_1127.kwi` (15,164,495 bytes, SHA-256 `39431b79ed849be627c13be586019ceaab34470a534b76c385f73f1748d367ca`), `15TDANNA-CA01_2215.kwi` (61,223,004 bytes, SHA-256 `f971179f82d7aa1362ad54d8e26bc926de1936173dba42fbce8a24e660bf059a`) and `15TDDANA-CA01_2215.kwi` (25,860,972 bytes, SHA-256 `a30a96eddf58901992188dbabcab4c27ceefc3f6cc67937d26d79e9d3c167f3e`). Bulletin [T-SB-0234-17 Rev2](sources.md#bulletins) lists the same three Model IDs for Entune Audio, Entune Audio Plus and Entune Premium Audio, at newer versions (`_1134` and `_2239`). The bulletins' pattern puts `CA…` with Denso-Ten ([who built it](identify.md#who-built-it)).

The header has a different layout from the `17T` and `19T` files: 848 bytes for two and 902 for the Premium one. After the Model ID come entries labelled `name` and `data`, then `nam1` onward, each followed by `update` and a version such as `UU.11.27`, `CU.22.15` or `EU.22.15`. The part names read are `SH Base`, `Middle ware`, `Kernel`, `Device Driver`, `Bluetooth`, `Audio`, `Voice Recognition`, `Boot` and `BootSig`, and the Premium file adds `Navigation`. One entry in each shows no name of four or more characters. What `UU`, `CU` and `EU` stand for wasn't checked.

The payloads begin with the same four bytes in all three files. Their entropy is about 7.44 over the first megabyte, against 8.000 for the Audio files, about 1% of the 16-byte blocks repeat, and the shift tests dip only slightly at 32 and 64 (7.96 and 7.97, against 7.99), nothing like the navigation files. So they aren't built like the `17T` and `19T` files. Whether they're encrypted, compressed or neither wasn't tested.

## Checked again with REA

On 1 Dec 2026 the nine update files above were run through [REA](sources.md#other-pages) 6.10.1, a reverse-engineering toolkit made for AI agents, from its command line. They went through REA 7.0.0 the same day, and every number below came out the same. The copies sat in an empty scratch folder, and nothing in them was run. It's the first time REA was used on these notes. The earlier reads were done with `xxd`, binwalk, unblob and short Python scripts. Four of its commands were used:

- `inspect-artifact` turned all nine down as an "unsupported binary format". REA has no reader for `.kwi` files.
- `inspect-byte-entropy` measured each whole file in 64 KiB blocks.
- `inspect-firmware-regions` hands the file to binwalk 3.1.0 ([ReFirmLabs, 2024](sources.md#other-pages)). It takes files up to 128 MiB, so the six bigger files went through in 128 MiB pieces.
- `extract-firmware` hands the file to unblob 26.6.4 ([onekey-sec, 2026](sources.md#other-pages)), which carves out the parts it recognises. It ran on 7.0.0 only, once unblob was installed on the machine, on the same 128 MiB pieces.

The table counts the full 64 KiB blocks after the first one, which holds the header.

| Files | Blocks under 7.99 bits per byte | Lowest block | binwalk candidates |
|---|---|---|---|
| Audio: `EA12`, `EA02`, `EAP8`, `EAP7` | none | 7.9959 | 297 to 354 per file |
| Navigation: `DA02`, `DA50` | 42% and 38% | 4.7264 | 440 and 486 |
| Older: the three `CA01` files | 57% to 87% | 0 | 23 to 103 per file |

![Nine strips of entropy, one per update file. The four Audio files sit flat at the top. The two navigation files dip to about 4.7 in places. The three older files sit near the top and drop in their last 0.3 MB or so](entropy-map.png)

<sub>Each strip runs the whole length of its file. Drawn with matplotlib from REA 7.0.0's block entropy.</sub>

- The Audio files measure random-looking all the way through, as [the Corolla's own file](#the-corollas-own-file) did by hand. For `EA02`, `EAP8` and `EAP7` that now covers the whole file. Before, only the first megabyte of each was measured.
- About two in five of the navigation files' blocks dip below 7.99, and none goes under 4.7264. A 32-byte key over zero bytes gives at most 32 different byte values, which is 5 bits per byte, so that floor fits [the XOR scramble](#its-payload-is-a-repeating-key-xor). The block map shows the dips but not the 32-byte period. That took the shift test above.
- The older files are the least random of the three groups, as their first megabyte was ([above](#three-older-denso-ten-pattern-files)).
- binwalk returned 2,397 candidates across the nine files, mostly zlib, GPG and Motorola S-record signatures. REA runs binwalk with `--search-all`, which tries every signature at every offset. Run without that option on the same 128 MiB pieces, binwalk found none in the Audio and navigation files, where REA's run found 2,222.
- In the older files, binwalk without `--search-all` found 12 of REA's 175: ten CRC-32 tables and two copyright strings.
- In the Audio files every candidate sits in blocks measuring 7.9959 or more. S-record files are text, which can't be that random, so the S-record candidates there aren't real. The rest of the 2,385 that need `--search-all` look like chance matches too, but they weren't checked one by one.
- unblob recognised nothing in any of the nine files. Each of the 22 pieces came back as one unclassified range, with no chunks and no files carved out.

Not run: no REA decompiler was used. The Camry's `EA00` file wasn't on hand, so its voice data wasn't checked again.

## Toyota's sunset notices

A search on 25 Nov 2026 found no official end-of-life notice for the head unit itself. What Toyota has retired is the online services ([sources](sources.md#toyota-pages)):

| Notice | What it says | The 2020 Corolla |
|---|---|---|
| Toyota's US *Toyota App Suite Sunset* | App Suite services stop "on or around October 30, 2023" | listed (Corolla 2012 to 2023, Continental US) |
| The same notice, on Scout GPS Link | support ends after 30 October 2023 for select 2016 to 2018 models | not listed |
| Toyota Canada's Entune help centre | App Suite discontinued in October 2023, and Scout GPS Link support ended on 30 October 2023 | listed in both, for Canadian models |
| Toyota's US connected services terms | the cars that lost features when Verizon's 3G network closed in 2022 | not listed |

- The US notice says Wi-Fi, display notifications, Remote Authorization, HD Traffic and HD Weather keep working where a car has them, and Bluetooth apps still pair.
- It also says a software update to remove the App Suite icons would come out on 30 October 2023 "for certain models and model years". On 24 Nov 2026 the newest file the owner portal had for the Corolla's Audio unit was released on 31 August 2021 ([the Corolla's own file](#the-corollas-own-file)), so that update wasn't on the portal for it then.
- Toyota announced its next multimedia system on 11 June 2021, to debut late that year. The announcement doesn't name Entune, though Wikipedia cites it for Entune being phased out from 2021 ([sources](sources.md#other-pages)).
- Whether a 2020 Corolla can still sign up for Safety Connect today isn't answered by anything read.

## How each part is known

The grades are the four that [sources](sources.md) defines. A part that mixes two has a row for each.

| Part of this page | Grade | Rests on |
|---|---|---|
| What the owner portal asks for and offers, and what its page showed for one 2020 Corolla | Read in a document | Toyota's portal page and download guide, read 24 Nov 2026 |
| That the bulletins list `.kwi` files by relative path, and that the older bulletins use the same pattern | Read in a document | the bulletins named in the text |
| That 2014 Lexus head units took `.kwi` files, and the timestamp fix | Read in a document | Lexus tech tip L-TT-0168-14, read 1 Dec 2026 |
| That T-SB-0041-23's 2023 units take `rb_update` zips, and its USB drive rules | Read in a document | the bulletin's applicability box, file table and download notes, read 1 Dec 2026; none of the zips was downloaded |
| That Toyota's service site answers those paths with a login redirect | Read in a document | the site's own reply, checked 25 Nov 2026; the page doesn't say how the reply was read |
| That the bulletins send you to TIS for the USB drive requirements | Read in a document | the bulletins' own wording; getting into TIS, and its cost, wasn't checked |
| The steps in the car, and the warnings | Read in a document | T-SB-0071-20 Rev1, T-SB-0046-20 and T-SB-0044-20 |
| The header fields, part table and file sizes of the Corolla's `EA12` file, the Camry's `EA00` file and the `EA02` file | Read in a document | each file's own header, read without running it; the page doesn't say a checksum was checked |
| What the numbers in the header mean (header length, section end, sizes) | Worked out | lining up the fields across files; the page marks several as "purpose not established" |
| That the 256 unexplained bytes may be an RSA signature | Worked out | their size alone, and the Pioneer aftermarket format in [related](related.md); the page says it is unproven |
| That the payloads look encrypted | Worked out | entropy, chi-square, repeated-block and shift measurements the notes ran on the files; the page says they can't prove it |
| What REA reported on the nine files: the format check, the block entropy, binwalk's candidates and unblob's result | Worked out | the reports from REA 6.10.1 and 7.0.0, which match, run on 1 Dec 2026 without running anything in the files |
| That the binwalk candidates that need `--search-all` are chance matches | Worked out | none of them shows up without that option on the same 128 MiB pieces, and in the Audio files they sit in blocks measuring 7.9959 or more; they weren't checked one by one |
| That the part sizes are unpacked sizes, and how a loader would use them | Worked out | adding the sizes up; the loader steps are the usual pattern, not read from the unit |
| That `SNAPSHOT` is a quick-boot image | Worked out | Keen Security Lab's teardown of a different unit and Pioneer's source release; the page calls it likely, not checked |
| That the Camry-named file may not be the Corolla's | Worked out | its Model ID against the bulletins; why the portal gave it isn't known |
| The installation on the 2020 Corolla | Seen on a real unit | the repo's owner's unit and photos, 24 Nov 2026 |
| What the encryption protects | Worked out | Keen's teardown and the Pioneer aftermarket write-ups, which are about other units; the Corolla's own unit wasn't checked |
| The navigation file's header | Read in a document | the file's own header, read without running it, 25 Nov 2026 |
| The navigation file's scrambling, and what lies under it | Worked out | measurements the notes ran on the file; what the payload holds, and the link to KIWI, wasn't settled |
| The KIWI format and the club-lexus.ru tool list | Read in a document | the FISITA abstract, the GitHub project and the archive's listing; nothing from the archive was downloaded |
| The `DA50`, `EAP8`, `EAP7` and `CA01` files' headers | Read in a document | each file's own header; where each was downloaded wasn't recorded |
| The measurements on those files, and what they suggest | Worked out | the notes' own tests; whether the `CA01` payloads are encrypted wasn't tested |
| Which maker goes with the `CA` letters | Worked out | the bulletins' titles; Toyota doesn't state it |
| What Toyota retired, and when | Read in a document | Toyota's US and Canadian pages |
| That no end-of-life notice for the head unit exists | Worked out | one search on 25 Nov 2026, which shows only that none turned up |
| That Entune was phased out from 2021 | Secondhand | Wikipedia's Entune page, citing Toyota's announcement, which doesn't name Entune |
