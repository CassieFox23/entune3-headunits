# What runs inside

## Automotive Grade Linux

Toyota picked [Automotive Grade Linux](https://www.automotivelinux.org/) (AGL) for this generation. AGL is an open source project hosted by the Linux Foundation: a Linux-based operating system and app framework that carmakers and suppliers build on together.

From the Linux Foundation's [announcement](https://www.linuxfoundation.org/press/press-release/automotive-grade-linux-platform-debuts-on-the-2018-toyota-camry) of 31 May 2017:

- Toyota adopted the AGL platform for its next-generation infotainment system.
- The 2018 Camry would be the first Toyota on the US market with the AGL-based system, and it would "roll out to most Toyota and Lexus vehicles in North America".
- Toyota "actively contributes code back to the AGL platform and will be sharing additional code as their next-generation infotainment system is rolled out."

[Wikipedia's Entune page](https://en.wikipedia.org/wiki/Toyota_Entune) says Entune 3.0 is based on AGL, and that earlier Entune versions ran BlackBerry's QNX.

AGL's own code is public and free to download. The main code is on AGL's [Gerrit server](https://gerrit.automotivelinux.org/gerrit/), and [git.automotivelinux.org](https://git.automotivelinux.org/) is AGL's browsable index of its git repositories. Its [GitHub organisation](https://github.com/automotive-grade-linux) holds side projects and a few development mirrors, and its description there points back to Gerrit. It's the shared base, though, not Toyota's build of it.

### AGL's licences

AGL isn't under one licence. It's a whole Linux distribution, so it's a stack of them. Read on 24 Nov 2026:

- **The build recipes.** The [`LICENSE` file](https://git.automotivelinux.org/AGL/meta-agl/tree/LICENSE) in `meta-agl`, AGL's core layer, calls it "a mix of MIT and GPLv2". The recipe metadata is MIT, scripts default to GPL version 2 only, and source kept beside a recipe follows the licence that recipe names. The one in `meta-agl-demo` opens the same way.
- **AGL's own apps and services.** The three opened here are Apache 2.0: [`agl-service-hvac`](https://git.automotivelinux.org/apps/agl-service-hvac/tree/LICENSE), [`homescreen`](https://git.automotivelinux.org/apps/homescreen/tree/LICENSE) and [`flutter-ics-homescreen`](https://git.automotivelinux.org/apps/flutter-ics-homescreen/tree/LICENSE). That's three of the 209 projects under `apps/` and `src/` on the Gerrit server, a sample and not a survey.
- **Everything AGL pulls in** keeps its own licence. The Linux kernel, for one, is GPL-2.0.

Why it matters for a head unit: MIT and Apache 2.0 let a maker ship changed code without publishing it. The GPL and LGPL parts are the ones that come with a right to their source. So a unit running AGL doesn't mean its maker owes anyone the whole system, only those parts. Which parts those are is what the unit's own notices should list ([open source notices](#open-source-notices)).

## An Android exception

[DiPlay-Pioneer](https://github.com/gggggggg9910/DiPlay-Pioneer) is a CarPlay app for Pioneer-built Toyota head units. Its [platform notes](https://github.com/gggggggg9910/DiPlay-Pioneer/blob/main/docs/PIONEER_HEADUNITS.md) describe the one unit it was tested on:

| | |
|---|---|
| Car | Camry XV70 (8th generation), "A-screen navigation trim" |
| Software family | Pioneer OEM, `jp.pioneer.ceam.*` |
| Firmware | `2.0.0-rfp-rc6` |
| Chip | NXP i.MX6 DualLite, four Cortex-A9 cores |
| OS | **Android 7.1.2** |

So at least one Pioneer-built Toyota unit runs Android, not AGL. The notes don't say which country's Camry that is. The repo was made on 23 Nov 2026, and its notes say every claim was checked on that one unit. Nothing in it has been checked here beyond reading its docs.

**Open question:** do the US Entune 3.0 units, Pioneer ones especially, run AGL or Android? For Pioneer's Renesas boards, its own source release is a Yocto Project build that never names AGL, and its kernel has Android's drivers switched on: see [Pioneer's source release](#pioneers-source-release) and [what the kernel is set up for](#what-the-kernel-is-set-up-for).

## Inside a related unit

The closest public teardown is Tencent Keen Security Lab's [write-up](https://keenlab.tencent.com/en/2020/03/30/Tencent-Keen-Security-Lab-Experimental-Security-Assessment-on-Lexus-Cars/) of a **2017 Lexus NX300**, from March 2020. It isn't a Corolla and it doesn't name the unit's maker, so read it as a relative, not as the unit in these notes. What Keen found:

- The head unit is two parts. The **DCU**, Display Control Unit, is the main one. The **MEU**, Multimedia Extension Unit, only supplies map data. A USB Ethernet cable joins them.
- The DCU's main board has a Renesas R8A779x chip with two Cortex-A15 cores, a Broadcom BCM4339 for Wi-Fi and Bluetooth, two 512 MB RAM chips, an 8 GB eMMC and an 8 MB SPI NOR flash.
- U-Boot sits in the NOR flash. The eMMC holds a Linux kernel, a device tree, a ramdisk and ext4 filesystems, plus "a snapshot image of Linux system that is used to enable quick boot". Second copies of the boot parts are kept for A/B updates.
- A second board, which Keen calls the uCOM board, carries two small controllers that talk to the car's CAN bus.
- That unit "does not support secure boot".
- Keen got root on the DCU over Bluetooth, with no touch needed, and from there sent messages onto the car's CAN bus.

Keen calls the system Linux. It doesn't mention AGL or Android.

[Toyota's statement](https://global.toyota/en/newsroom/corporate/32120629.html) says it reproduced the results, that they "do not control steering, braking, or throttle", that vehicles then in production already had a fix, and that owners of some vehicles on the road could update the software.

Why it matters here:

- Toyota's Entune 3.0 bulletins use the same two names, DCU and MEU, and the Corolla's own Software Update screen says DCU ([identify](identify.md#what-the-id-means)).
- The parts of an Entune 3.0 update file line up with that layout: `UBOOT`, `KERNEL`, `RAMDISK`, `SYSTEM`, and a `SNAPSHOT` that is most likely the same kind of quick-boot image ([updates](updates.md#inside-one-update-file)).
- A Japanese advisory on a related Bluetooth flaw, [JVNVU#99396686](https://jvn.jp/en/vu/JVNVU99396686/), says the affected "2017 Model Year DCUs" went into the LC, LS, NX, RC, RC-F, **Camry and Sienna** built from October 2016 to October 2019, everywhere but Japan. The 2018 Camry and Sienna are Entune 3.0 cars ([sources](sources.md#bulletins)). The Corolla isn't on that list.

Keen wrote that a full report would follow in 2021. A search on 25 Nov 2026 found none, and no later Lexus or Toyota post is on the front page of Keen Lab's English site.

## Open source notices

Linux and many of the parts around it are GPL-licensed, so a car that ships them owes buyers the source for those parts. Toyota's [vehicle software licence](https://www.toyota.com/content/dam/toyota/privacyvts/pdf/vehicle-software-end-user-license-agreement.pdf), section 5, says the vehicle "may contain free/open source software", and that more information on it "is provided via the Additional Terms – typically, in your Vehicle's Owner's Manual(s)". What those licences, Toyota's own and US law each allow is in [rights](rights.md).

A web search on 24 Nov 2026 turned up no public download of Toyota's source for these head units. The unit itself turned out to be the way in. For the other makers' units it's still open. Panasonic keeps source pages for its car products under `car.panasonic.jp/oss/`, each at a short code (one opened on 25 Nov 2026 was `h04lmm2`), with no index and no product name on the page. A Panasonic-built unit's own screen would have to give its code.

**What two Toyota manuals point at.** The Highlander and Highlander HV navigation manual ([OM0E140U](sources.md#toyota-pages)) and a second navigation manual, [OM62086U](sources.md#toyota-pages), whose text names no model, each have a box on page 14 of the PDF headed "Software license for the 12.3-inch display" (OM62086U prints "12.3 inch"). It says the display contains free/open source software, and that the licence information and source code are at `globaldenso.com/en/opensource/ivi/toyota/`, a DENSO address.

Both manuals' Connected Services overview (pages 374 and 309 of the PDFs) print a second DENSO address, `denso.com/global/en/opensource/dcm/toyota/`, in a "Free/Open Source Software Information" note beside the Safety Connect text. Which part that note covers isn't stated; the folder is called `dcm`. Neither address was requested. denso.com answered every automated request with an error on other pages of that site (checked 25 Nov 2026), and the older `globaldenso.com` address wasn't tried. The `ivi/toyota` page itself was read by hand in a browser afterwards, and what it offers is described below.

The Highlander manual marks its "Toyota multi-operation touch" (part of the screen that shows the air conditioning, seat and audio screens) as "12.3-inch display model only" (page 31), and prints a QNX copyright line on that screen's settings (page 32). None of that says who built the head unit's main computer, and it doesn't settle whether the `DA` files are Panasonic's ([who built it](identify.md#who-built-it)). It only shows Toyota sending readers to DENSO for the 12.3-inch display's software. The Corolla owner's manual and the 2018 multimedia manual, searched for "open source", "source code" and DENSO, print no source address.

**What DENSO offers at `ivi/toyota`.** A browser was needed for this, since denso.com refuses automated requests, so the pages were read through pastes and the files saved by hand ([DENSO's pages](sources.md#other-pages)). The page's entries are, under Navigation, TOYOTA Multimedia (2022 or later), the Prius PHV and Prius Prime navigation (2016 or later), and LEXUS/TOYOTA Navigation (2013 or later); under Display, LEXUS/TOYOTA Display (2015 or later); then a Locator (2020) and a Japanese Autono-MaaS signage entry (2023 or later). The Multimedia, Prius, Locator and signage entries were not opened.

The Navigation entry has two sub-entries, "2015 Model or later" and "2013-14 Model", each with a licence list and a source download. Two source archives were downloaded from it and read, never run: `sourcecode_to13001_00.zip` (397,129,935 bytes) and `sourcecode_to15001_00.zip` (406,383,564 bytes). Which sub-entry each belongs to isn't stated; their names say 2013 and 2015.

Both are a folder of source RPMs: `meego-release-1.2.0`, glibc 2.11.90, systemd 35, gcc 4.5.1 and GStreamer 0.10, with Intel EMGD graphics source and a PCIe module. The kernel is `kernel-fastboot-2.6.37.6` (release 34.1 in the first, `35.1_DLK0041` in the second), whose spec is named `kernel-android-intel-crossville_lapis-fastboot` and is built from an `android-2.6.37` tarball with patches that name Intel's Tunnel Creek and an ML7213 chip. That's an Intel x86 system from the MeeGo era, not a Yocto or AGL one and not an R-Car one.

The kernel's patches and the system-update changelog name DENSO as the maker ("Support Denso 3S board", "Copyright (c) 2013, Denso Corporation", a DENSO address), so these are DENSO's own units. Toyota, Lexus and Entune were searched for in the specs, patches and small source files of every RPM, and in the loose files, and not found. The upstream tarballs inside the RPMs weren't opened. A "2015 or later" label here doesn't mean a newer platform: that entry's kernel is the same 2.6.37.6 line.

The Display entry has three sub-entries, "2019 Model or later", "2017 Model or later" and "2015 Model", with a licence list and no source download. All three licence files were read. The 2015 and 2017 files are the same text apart from blank lines. They open with `eT-Kernel` and credit eSOL's changes to T-Kernel, the T-Engine Forum's real-time kernel. The 2019 file credits T-Kernel itself, "under T-License granted by the T-Engine Forum". After that, all three are permissive notices, mostly BSD-style (NetBSD, Berkeley and others). There's no Linux, GPL or LGPL text in any of them, and none of the distinctive packages from the [Corolla's Audio unit](software-information.md) list that were checked (iptables, TagLib, libsoup, Qt, the SGX driver kit, the Renesas parts and `chrome-38`). No source is offered, and BSD-style licences don't require it (general knowledge).

Three more archives were saved from the same site.

- One came from the site's `navi_2016model_us` folder, the "TOYOTA US PRIUS PRIME / PRIUS Navigation" page, which was read through a paste ([DENSO's pages](sources.md#other-pages)).
- The other two came from the `navi_2022model_rev` folder, whose name fits the "TOYOTA Multimedia (2022 Model or later)" entry. That page wasn't opened.

`sourcecode_to16001_00.zip` (370,151,876 bytes) holds source RPMs tagged `.kc23`:

- The RPMs are eglibc 2.13, systemd 44, zypper, `AudioManager` and `dlt-daemon` (names from the GENIVI automotive project), bluez 5.30, and Intel graphics and media parts.
- Its kernel is `plk-adaptation-byt-ivi-brd-3.8.0-41.79.1.kc23`, built from `linux-3.8.0.tar.bz2`.
- The patches' names mention Intel's Bay Trail (`byt`), EMGD graphics and Tizen IVI 1.2. Some patch text says "Denso ticket" or "denso: emgd".
- So that's Linux 3.8 on an Intel x86 board built for DENSO, and not a Yocto, AGL or R-Car one as far as the names show.
- A search of every RPM's specs, patches and small files found DENSO and no Toyota, Lexus or Entune.

The Prius page has two entries, "2019Model or later" and "2016-18 Model". Each has a License Information and a Source Code link.

- The 2019-or-later Source Code link answered 404 when tried by hand in a browser on 25 Nov 2026. So did a zip named `sourcecode_to16003_00.zip`, tried earlier, so that pack wasn't read.
- The maintainer says `license_to16001_00.txt` is the 2016-18 entry's licence file, so `to16001` is the 2016-18 entry.
- The 404 link fits the 2019-or-later one by the numbers, though nothing says so outright.

`Source Code_CCU_2022.zip` (731,663,227 bytes) and `License Information_CCU_2022.zip` go together, going by their names. The source folders are `Linux/` (glibc 2.24, glib 2.48.2, GStreamer 1.10.2, `AudioManager`, `dlt-daemon`, and no kernel archive among the file names), `Graphics/` (an Intel IPU4 capture source named for a DENSO "jp-hv-ivi"), `QNX-PF/`, and three Japanese-named folders for telematics, navigation and a hypervisor, the last holding QNX 7.0 patches. The licence text lists 744 package lines ending `corei7_64`, Yocto-style names such as `busybox-1.24.1-r0.corei7_64`, and mentions QNX 24 times and DENSO 22. That looks like a QNX hypervisor with a Yocto-built Linux on Intel x86-64. The licence file inside the zip is dated 21 September 2023 and the folder name says 2022, so it's later than Entune 3.0.

The licence file `license_to16003_00.txt` (1,708,204 bytes) was saved from that Prius page. Its number matches the zip that answered 404, which fits the 2019-or-later entry; the page entry it's under wasn't stated. If that's right, it's the licence list of a system sold from 2019. It has 131 headings and opens with a component label, `Entune_Service`. That label covers liblua, CMake, pugixml, libjpeg and a block marked `Entune_Service（SDL)`, which is the SmartDeviceLink core (copyright 2016 Ford Motor Company, with a link to `smartdevicelink/sdl_core`).

Other headings include `HmiProduct`, `navigation`, `audio_service`, `adit-ivi-shell-kp_weston`, `audiomanager`, `dlt-daemon`, `eglibc`, `libva-intel-driver`, `mesa-dri-i965-driver`, `zypper`, `plk-adaptation-byt-ivi-brd-firmware`, Qt, and two libraries named `libvocon3200_pron` and `libVRI`.

All 24 package names checked from the 2016 pack are in it too, so the two describe the same platform: Linux 3.8.0 on Intel Bay Trail. There's no QNX, Yocto, AGL, Renesas or T-Kernel text in it, and nothing names Toyota or DENSO. It's the one licence list read here that names Entune.

Whether this family has anything to do with the Entune 3.0 head units, which this repo found on Renesas R-Car chips, wasn't established. The [Corolla's Software Information list](software-information.md), partial as it is, has none of these names.

The 2016-18 entry's licence file, `license_to16001_00.txt` (1,463,639 bytes, 28,069 lines), lists the same platform: 129 headings against the other list's 136, with `audiomanager`, `adit-ivi-shell`, `HmiProduct`, `liblua`, `libwebsockets`, `libVRI` and the voice library in both. What the later list adds, and this one lacks entirely, is the `Entune_Service` label (25 mentions), the SmartDeviceLink block, CMake, pugixml and a package called `fbrws`. The 2016-18 list doesn't mention Entune at all. One package differs in name, `plk-adaptation-byt-ivi-brd-product` here and `...-firmware` in the later list. So by these two licence lists, the Entune service software shows up on this Intel platform with the 2019-or-later entry. That's a statement about the lists, not about what either system does.

What this adds up to: nothing read from DENSO's `ivi/toyota` site is an R-Car, Yocto or AGL source release for the Entune 3.0 years. The Navigation and 2016 sets are Intel systems, the one Yocto-style set is from 2022 or later, and the Display entries are licence lists. Which entry, if any, is the Highlander's 12.3-inch display wasn't established; the Display (2019 or later) entry is the one in those years, and it's a T-Kernel system, though the next paragraph gives a reason to doubt it covers that screen. Whether that display is a separate box from the head unit's main computer wasn't checked.

**Two more DENSO pages: `ivi/tmot` and `tm/toyota`.** Both were read through the maintainer's pastes on 25 Nov 2026, and neither was fetched here ([DENSO's pages](sources.md#other-pages)). The `ivi/tmot` page is headed "Toyota Multi Operation Touch". The paste lists eight entries and no link addresses: JP Crown (2018 Model or later), Highlander (2020 or later), Harrier (2020 or later), Venza (2021 or later), Mirai (2020 or later), Crown (2020 or later), Land Cruiser (2021 or later) and "LEXUS LX Fr Heater Control Panel" (2022 or later). The Highlander entry matches the manual the notes cite ([OM0E140U](sources.md#toyota-pages)) by name only. What's on its list isn't known.

For `tm/toyota`, no page text was pasted, only two licence texts, one after the other in the same paste. The maintainer gave two addresses for them, `license.txt` and `license2.txt` (under `opensource/tm/toyota/`), and which text is which isn't stated. The first runs from paste line 4 to 8,502 and has 16 "QNX(R) OS for Safety 2.1" headings, one "NVIDIA DRIVE(TM) OS 5.1 QNX" and one "INTEGRITY® RTOS". The second runs from line 8,508 to 20,896 and has 16 of the QNX headings, one "NVIDIA DRIVE(TM) OS 5.2 QNX" and two INTEGRITY ones. Each is then BSD, X11, OpenSSL, ISC and similar texts. The GPL shows up only in dual-licence wordings ("the GPL, or the BSD license, at your option") and one clause about combined software. In both texts, the words Linux, Toyota, DENSO and Entune don't appear. The page's own entries weren't pasted, so which products it covers isn't known.

Set beside each other, the Highlander manual prints a QNX copyright line on its 12.3-inch screen's "Toyota multi-operation touch" settings (page 32, above), and a `grep` count finds no QNX in any of the five licence lists saved from `ivi/toyota` (the three Display ones and the two Prius ones). QNX is in the CCU 2022 list (24 lines) and in both `tm/toyota` texts. So the Display (2019 or later) list, which the manual's pointer leads to, doesn't plainly cover that screen. The Highlander's `ivi/tmot` entry is a candidate, and that's an inference from names and counts: its list wasn't read.

**Denso-Ten's source pages.** Denso-Ten, the maker the bulletins give for the `CA` files, publishes source at `denso-ten.com/support/source/oem/<code>/`, one page per product code.

- There's no index (the folder addresses answer 404), and the pages read name no product.
- [OM62086U](sources.md#toyota-pages) prints one, code `pvm`, in a "Software license" note on its Panoramic view monitor page (vehicles with Toyota Teammate Advanced Park). That page holds eT-Kernel notices ([denso-ten.com](sources.md#other-pages)).
- Another, `oem/17`, offers `OSS_SOFT_PACK.zip` (230,096,727 bytes, dated 19 June 2024 by its server). It was downloaded and read, never run, and it isn't in this repo.

What `OSS_SOFT_PACK.zip` holds:

- A folder `Open_SRC-17CY-r1067` with 94 source archives, many named like Yocto recipes (`eglibc_2.19-r0`, `busybox_1.22.1-r0`), and a U-Boot archive.
- One archive is `linux-kernel-3.10.101-ltsi_3.10+svnr836-r0`. Its root `Makefile` reads version 3.10.101 with the extra "-ltsi".
- That kernel carries board files named `ften` for Renesas R-Car M2 and M2-N chips (`board-ften-r8a7791.c`, `board-ften-r8a7793.c`), ten `ften_*` default configurations, and device trees whose model names include "MOP NA-CD", "MOP ROW-DVD" and "MOP-SMP".
- `ften` fits Fujitsu Ten. The files carry lines such as "Copyright (c) 2014 FUJITSU TEN LIMITED and Sky Co., LTD." (`drivers/gpu/drm/rcar-du/rcar_du_lvdscon.c`) and "Copyright (c) 2015, FUJITSU TEN LIMITED" (`rcar_du_kms.c`). That company later became Denso-Ten (general knowledge, not read here).
- It's the same shape as [Pioneer's release](#pioneers-source-release): a Linux 3.10 kernel, U-Boot and a Yocto-style userland on R-Car Gen2 chips.

Nothing read ties this pack to Toyota or to Entune 3.0. Every file under 8 MB in all 95 entries was searched for Toyota, Lexus, Entune, Scion and other car makers' names. Toyota and Lexus turned up only in stock files, such as a TV tuner driver's `TOYOTA388`, a domain-name list and a SCSI card's "Lexus" name. The one car-maker trace that isn't stock is a library path named `Nissan0601` in an Eclipse project file inside `evo_socket_adapter_rca13`. A folder name doesn't say whose unit this is. Whether `17CY` is a model year, and whether a "MOP" board is any car's head unit, wasn't checked.

Pioneer's own source release carries the label too (a U-Boot comment reading "17CY ubiquitous quick boot solution", a "17CY opening feature" setting, and the library branch names above), so `17CY` looks like a project or year label that more than one maker's code carries. It names no car maker. The `eclipse/17` page next door lists AVN model numbers, not Toyota's ([denso-ten.com](sources.md#other-pages)). Two other codes, `14f` and `gi3`, are in the next paragraph.

**Denso-Ten's `14f` and `gi3` pages.** Both were opened on 25 Nov 2026, and neither names Toyota, Lexus or Entune where it was looked. That's a case-insensitive `grep` of `gi3`'s four licence files, and of the file names (not the contents) in `14f`'s zip. Only four small members of `14f`'s zip were read.

- **`14f` is an older platform.** Its page is a licence text with a link to `sourcecode.zip` (549,186,084 bytes, dated 19 June 2024 by its server). Its file list was read by HTTP Range requests (43,340 entries, 876,172,503 bytes unpacked), along with four small files inside it. The kernel is Linux 2.6.35.7, with Renesas `arch/arm/mach-shmobile` board files, one of them `board-ftenbb.c`. Its U-Boot's `Makefile` carries Wolfgang Denk's 2000-2010 copyright line, and it has a `board/fujitsuten/rma1_13PF/` board whose names nothing explains.

  The root file system comes as two tarballs, `target.tar.gz` and `devel.tar.gz`. The board folder has `ftensign.c`, 104 bytes: a 16-byte constant of `0x55` in a section named `.ften_sign`. That's a placeholder; what fills it or checks it wasn't read. The 15T `CA01` update files list a `Boot` and a `BootSig` part ([updates](updates.md#other-update-files-read)), and the two may be related, but that's a guess from the names. Nothing ties this pack to a car either.
- **`gi3`'s lists name a 3.10 kernel and a 2014-style userland.** The page offers four licence files, for four groups of numbers it doesn't explain (ten from `135103` to `135124`, three from `133136S` to `133147S`, `131155` and `130218S`). Source is offered for the first three groups only, in ten, nine and ten parts of `.tgz` files, each part 73,400,320 bytes where one was checked; `130218S` has a licence file and no source section, and a guessed `130218S_part.tgz` answered 404.

  Four part files were checked by `HEAD` (the first parts of three groups and the second of the first), and none was downloaded. The four lists have 359, 179, 172 and 192 headings. The first has each text in English and then in French, so 189 distinct. They share eglibc 2.19, systemd 211, BusyBox 1.22.1 and dbus. By general knowledge that mix is what a Yocto Project build of 2014 carries; the lists don't say Yocto.

  Their kernel entries are labelled `kernel-E2-3.10` (the first two lists), `kernel-E2-2.7.5` and `kernel-E2-2.3.8`, and the `130218S` list also has `kernel-3.10.31-ltsi-1.0`, the one group with no source on the page. Pioneer's platform source also names Linux 3.10.31. The `E2` may be the R-Car E2, the chip of Pioneer's boards; nothing in the files says so. The lists' `u-boot-` entries read `2003.01.01`, `1.0.0` and `0.9.7`. The first may be a typo for 2013.01.01, the version in Pioneer's release; the other two look like labels. No source from `gi3` was read.

By those labels, `gi3` is the nearest thing found on Denso-Ten's site to Pioneer's kernel-and-Yocto release, and nothing read says a Toyota unit carries it.

**The software information screen.** A Toyota multimedia owner's manual from 2018 ([OM52L19U](https://assets.sia.toyota.com/publications/en/omnav-s/OM52L19U/pdf/OM52L19U.pdf), page 42 of the PDF) lists the General settings items. Near the one for updating software versions is this:

> Select to display the software information. Notices related to third party software used in this product are enlisted. (This includes instructions for obtaining such software, where applicable.)

So the head unit itself should say how to get the open source parts. Which car that manual is for wasn't read.

On one 2020 Corolla's Audio unit, it does. The screen is titled Software Information and is one long scroll. It opens:

> You can get corresponding open source code and software license information from the following URL.
> http://www.oss-pioneer.com/car2/nt/0003/

Then it points to gnu.org for the GNU General Public License version 2 and, as the screen words it, the "GNU Library General Public License Version 2.1". After that it lists the open source parts with their versions and licences (one line reads `TagLib(1.9.1) Copyright (C) 2002-2008 Scott Wheeler ... Licensed under LGPL v2.0`) and carries licence text, the GPL version 2 among it. A partial reading of the whole list is in [software-information](software-information.md).

## Pioneer's source release

The address on that screen is live. Its [file list](https://www.oss-pioneer.com/car2/nt/0003/files/index.html) is headed "Car Navigation Source Code" and "GPL/LGPL source code". Read on 24 Nov 2026, with sizes as the page prints them:

| Set | Dated | Files |
|---|---|---|
| Version 1.000 or later | Jul 1, 2018 | `App.zip` (482.8 MB), `App_ReadMe.zip`, `PF.zip` (596.6 MB), `PF_ReadMe.zip` |
| Version 2.000 or later | Aug 1, 2019 | `App_v2.zip` (483.8 MB), `App_ReadMe_v2.zip`, and the same `PF.zip` and `PF_ReadMe.zip` |

The ReadMe archives, `PF.zip`, `App.zip` and `App_v2.zip` were read here without running anything. The apps archives have their own paragraph after the ReadMe one below.

**The platform (`PF.zip`).** It holds four tarballs dated 15 Sep 2017, one per board: `dione`, `rhea`, `mimas` and `titan`. The `dione` one carries the files for all four:

| Board | Chip | Cores | Memory in its device tree |
|---|---|---|---|
| Dione | Renesas R8A7794 | two Cortex-A7 | 1013 MiB |
| Mimas | Renesas R8A7793 | two Cortex-A15 | 1013 MiB |
| Rhea | Renesas R8A7793 | two Cortex-A15 | 1005 MiB |
| Titan | Renesas R8A7791 | two Cortex-A15 | 1008 MiB, plus a second bank of 1024 MiB |

- It's a Yocto Project build: `DISTRO = "poky"`, Poky 1.6.1 "daisy", built with `bitbake chinzan-image-oss`.
- The layers in its `bblayers.conf` are Poky's own, `meta-renesas` with `meta-rcar-gen2`, `meta-oe`, `meta-linaro-toolchain` and Pioneer's `meta-pioneer`.
- The kernel is Linux 3.10.31-ltsi, in a tree named `renesas-backport`. The bootloader is U-Boot v2013.01.
- The build notes name the outputs: a kernel image with its device tree, `u-boot.bin` and a root filesystem. That lines up with the `KERNEL`, `UBOOT` and `SYSTEM` parts of an update file ([updates](updates.md#inside-one-update-file)).
- `meta-pioneer` has a kernel module recipe named `snapshot-module`, beside `gles-module`, `adsp-module` and others.
- Each board's machine file sets a serial console at 38400 baud. A fifth machine file, `saturn15` (R8A7791), is there too, with no tarball of its own. Two more board names, `ganymede` and `europa`, turn up in `configs/` and in a GStreamer settings folder.
- The four tarballs are nearly one tree. Of 50,311 paths across them, 45,834 files are the same in all four, byte for byte. What differs is build output, each board's kernel settings, and a few source files.

**The apps side (`App_ReadMe.zip`).** Build notes for twenty parts, among them Qt 5.4.2, ffmpeg, PulseAudio, TagLib 1.9.1 and a "WebService" built from Blink's content shell. The version 2 ReadMe archive is the same file, byte for byte.

**The apps archives (`App.zip` and `App_v2.zip`).** Fetched and opened on 25 Nov 2026, nothing run. `App.zip` is 506,292,856 bytes with 26 entries and `App_v2.zip` 507,004,855 bytes with 28. The 26 shared entries are identical by size and CRC-32, and the version 2 set adds a patched `blkid` (`blkidP.zip`) and dnsmasq 2.78. What they hold is libraries, with a few Pioneer-side additions:

- **What's in them.** Qt 5.4.2's build environment is 413,765,588 of the 539,048,766 bytes in `App_v2.zip`. The rest: avahi and libdaemon, Chromium's `base` library with NSPR and xdg-mime, BusyBox, fdk-aac 0.1.5, ffmpeg, glib 2.38.2, GStreamer 1.2.3, iproute2 3.17.0, iptables 1.4.21, `ladspa.h`, libdatrie and libthai build environments, libnl 3.2.21, libsndfile, libsoup 2.45.3, a zip named `libsqlite3-navi` whose folder is `spatialite`, libudev, libwebsockets 1.7, npapi, PulseAudio 6.0, qrencode 3.4.4, Resample 1.8.1, soxr 0.1.2, TagLib 1.9.1 and a Thai font. Some carry Pioneer-side additions: PulseAudio has a `src/modules-iauto` folder with three files, among them an A2DP source module and a combine-sink module. Three files named `.tar.bz2` (`base_with_nspr_xdg_mime`, `ffmpeg` and `npapi`) are gzip files.
- **No `.kwi`.** The 28 files in `App_v2.zip` (the 26 in `App.zip` among them) were searched for `.kwi` in file names and text, and so were the archives inside them, one level down (171,354 files and folders seen in all). Qt's own source tarball was opened. Fourteen small ones weren't (test fixtures, three Java `.jar` files and a few single-file `.gz` files, nearly all in Qt's bundled test data), and those were searched as raw bytes only.

  It isn't a file name anywhere. The one literal `.kwi` in any file's contents sits in the compressed bytes of a PNG, and the other `kwi` matches are Unicode character names (`ETHIOPIC SYLLABLE KWI`), Xhosa translation text and compressed data. The top-level names are all libraries. The Pioneer-side additions seen are PulseAudio's `modules-iauto` files, a Thai font with a Pioneer copyright line and a SQLite build named `libsqlite3-navi`; no separate application folder is among them. The release is headed "GPL/LGPL source code", so that fits.
- **Branch names left behind.** Five of the library folders (fdk-aac, GStreamer, libsndfile, PulseAudio and TagLib) still hold a git `FETCH_HEAD` file. Between them they list 1,264 distinct branch names and 1,473 distinct tag names, fetched from a Gerrit server at `igerrit.storm:29418`, under `Src/17Model/17Cy/` (GStreamer's from `17Cy/vendor/renesas/`, the others from `17Cy/externals/`). Whose server that is isn't stated; the U-Boot files here credit Suntec Software, and nothing read says which company ran it.

  Of the branch names, 1,247 start with `17Cy/`. They include `17CY_T0_Stable_*` (20 branches, and 95 tags) and `17CY_T1T2_*` lines (37 and 148; the same digits as the tiers in the Model IDs, which is reading, not a stated link), `Demo/17CY_SDL_POC`, `Demo/17CY_NA_HDDIAG`, `Demo/370B_T2_MEU`, `Demo/TransEnd_Test_for_PANA`, `Demo/L2_Stable_Lexus_Touchpanel` (in the GStreamer, PulseAudio and TagLib files) and, in all five, `Demo/Toyota_DiagCross_Check`.

  They're labels, not code or commit messages. They show a project called 17Cy whose branches carry Toyota and Lexus names, and they don't say what Toyota or Lexus asked for, whose project it was, or that these builds shipped in the Corolla. They fit the `17` in the Model IDs being this platform ([identify](identify.md#what-the-id-means)). No people's names are recorded here from them.

What this settles, and what it doesn't:

- **The chip family.** These boards use Renesas R-Car Gen2 chips, going by the `meta-rcar-gen2` layer. That's the family of the R8A779x chip Keen Lab found in a Lexus unit ([inside a related unit](#inside-a-related-unit)). The Corolla's Audio unit is probably the Dione board, the smallest of the four ([below](#which-board-is-the-corollas-audio-unit)).
- **This unit.** The Corolla unit's own list names U-Boot 2013.01 and linux kernel 3.10 ([software-information](software-information.md)), the versions in this release.
- **AGL.** Nothing in the platform release names AGL. In all four tarballs the distro is plain `poky` and the layer list is the same. A search on 25 Nov 2026 of every text file in all four tarballs, the kernel tree included (about 40,900 files in each), found no "Automotive Grade", no `automotivelinux` and no GENIVI. The word "AGL" turns up in two stock kernel files only, as the name of a register block on Cavium Octeon network chips. The kernel's security settings point away from AGL as well ([below](#what-the-kernel-is-set-up-for)). A source release only has to carry the GPL and LGPL parts, so this doesn't rule out AGL code elsewhere in the shipped system. It does mean the base Pioneer published isn't AGL's own distribution.
- **Android.** This is a different platform from the one DiPlay-Pioneer describes ([an Android exception](#an-android-exception)): a Yocto Project Linux on Renesas chips here, Android on an NXP chip there. But this kernel is built with Android's own drivers switched on ([below](#what-the-kernel-is-set-up-for)).
- **An odd detail.** The apps ReadMes give an example toolchain path with `cortexa9` in it, which matches none of these boards' cores. Why isn't known.

### What tells the four boards apart

Each tarball carries the kernel settings it was built with (`renesas-backport/.config`). Read on 25 Nov 2026, the four agree on all but 43 options. The ones that matter:

| | Dione | Mimas | Rhea | Titan |
|---|---|---|---|---|
| Broadcom wireless driver (`BCMDHD`) | on | on | on | off |
| USB network host (`USB_USBNET`, CDC Ethernet, RNDIS) | off | on | on | off |
| MOST audio (`SND_SOC_RCAR_MOST`, `OS81092`) | off | off | on | off |
| Digital TV input (`DTV_TSIF`) | off | off | off | on |
| "17CY opening feature" (`DRM_RCAR_17CY_OPENING`) | on | on | on | off |
| Sound chip drivers | AK7738, Dirana3, X8107 | AK5720, CWX4627, Dirana3, X8107 | AK5720, CWX4627, Dirana3, OS81092 | AK4388, AK5720, CXD4907 |
| Built kernel with its device tree (`uImage+dtb`) | 3,658,034 bytes | 3,679,547 | 3,693,533 | 3,516,972 |

- **Titan is the odd one out.** No Wi-Fi driver, a digital TV input, and no "17CY opening feature". The `17` in these units' Model IDs may be that same 17CY ([identify](identify.md#what-the-id-means)).
- **Mimas and Rhea can talk to a second box over USB.** Keen Lab's Lexus unit joined its two halves with a USB Ethernet cable ([inside a related unit](#inside-a-related-unit)), and only these two have USB network host drivers on. That fits them being the boards with a navigation box, but nothing in the source says so.
- **Rhea alone has MOST**, a car audio network. Its image recipe also adds a part named `dtcpdrv`.
- **Dione is the small one**: the two-core Cortex-A7 chip, and its own set of sound chips.

### Which board is the Corolla's Audio unit?

Probably Dione. Two things point there, and neither is proof:

- **The kernel's size.** An update file's header gives a number for each part that looks like its size ([updates](updates.md#the-header-byte-by-byte)). For `KERNEL` it's 3,658,546 in the Corolla's Audio file and 3,658,242 in the 2018 Camry's Audio file. The kernel image Pioneer built for Dione, device tree included, is 3,658,034 bytes: 512 and 208 bytes less. The other three boards' images are about 21,000, 35,000 and 141,000 bytes away.
- **Wi-Fi.** The Corolla unit's own list names `dhd`, Broadcom's wireless driver ([software-information](software-information.md)). Titan's kernel is built without it. That only rules Titan out if the list is this unit's own. The source page it points to serves all four boards, so the list may be one notice they share.

The 2020 Corolla's Premium Audio file, `17TDT2NA-EA02`, which goes with a navigation box, gives the same `KERNEL` number as the Audio file, 3,658,546 ([updates](updates.md#one-more-17t-audio-file)). That's still nearest Dione's, not Mimas's or Rhea's, the two boards whose USB network drivers would fit a navigation box. So either the Premium Audio unit runs a Dione kernel too, or the size test can't tell the boards apart as well as it seems. Which one isn't known; this is worked out, not checked.

Why it isn't proof: the kernels in those update files are later builds than the one in this release, and a size can match by chance. A boot log or a chip marking on the car's own unit would settle it.

There's a third pointer. Used units with the same part number are labelled `AJDK102`, and the processor in that FCC filing's board photos has a lid reading `7794`, which matches the E2's R8A7794 on four digits ([identify](identify.md#what-the-board-photos-show)). Of the four boards here, only Dione uses an E2. That's the lab's unit, not the car's.

If it is Dione, the Corolla's Audio unit has a Renesas R8A7794 with two Cortex-A7 cores and 1013 MiB of memory.

### What the kernel is set up for

The same in all four boards' kernel settings:

- **Android's drivers are on, and Pioneer switched them on.** `CONFIG_ANDROID`, the binder, ashmem, the Android logger and the low memory killer are all set. The kernel tree's general settings file for these chips (`shmobile_defconfig`) has none of them. Pioneer's own kernel recipe adds each one by name. On the three boards that have it, the Broadcom driver is told to load its firmware from `/system/vendor/firmware/fw_bcmdhd.bin`, an Android-style path. U-Boot's boot command hands the kernel `androidboot.console` and `init=/init`. That's the kernel's side only. The published userland is still the Yocto Project build above, and nothing here shows what Toyota's own apps run on.
- **SELinux, not Smack.** SELinux is built in and set as the default security module, both by that same recipe. Smack is in the kernel tree but switched off. AGL's [Security Blueprint](https://docs.automotivelinux.org/en/quillback/03_Architecture_Guides/02_Security_Blueprint/06_Platform/) names Smack as its mandatory access control layer (that page is from a later AGL release than these units).
- **No Bluetooth and no CAN in the kernel.** Neither subsystem is switched on. So Bluetooth isn't run by the kernel's own stack, and the kernel has no CAN support of its own. Keen Lab found CAN on a separate board of small controllers in the Lexus unit. U-Boot's Dione settings have a serial link named `UCOM`, and its boot record tracks a "SubMicon" with its own A and B sides.
- **Not switched on:** kernel module signing, dm-crypt and dm-verity. Switched on: kexec and debugfs.
- **Storage:** an SPI NOR flash chip and an eMMC, the same pair Keen Lab found.

### Quick boot: what SNAPSHOT is

The `SNAPSHOT` part of an update file ([updates](updates.md#the-header-byte-by-byte)) is a quick-boot image, and the code behind it is Ubiquitous Corp.'s:

- `snapshot-module` builds a kernel module named `falcon.ko`. Its source files carry "Copyright (c) 2010-2011, Ubiquitous Corp.", and its recipe fetches from a repository path ending `QuickBoot/snapshot.git`. The kernel is built with `CONFIG_FALCON`.
- A comment in U-Boot's `saturn15` board file reads "17CY ubiquitous quick boot solution to boot snapshot". Dione's board file lists the boot modes: test, normal, quick boot, quick-boot create and quick-boot learning.
- `imgutil`, in the same layer, calls itself a "snapshot image utility". It works through `/dev/falcon` and keeps images in numbered banks: `save`, `restore`, `update`, `setbank`, `getbank`, `erase` and `info`. Its `update` takes one bank as the old image and writes the new one to another.
- `imgutil`'s update file is its own small format: a CRC-32, then a gzip stream that names the revision it goes from and to and carries page-by-page changes. It isn't a `.kwi`.

Nothing in the platform archive mentions a `.kwi`. The word isn't in any text file or file name in any of the four tarballs. In the Dione tarball, `.kwi` isn't in any of the 599 binary files either, or in the 1,481 files inside its nested archives. The apps archives, `App.zip` and `App_v2.zip`, were searched too, one level into their nested archives, and don't name one either (see the apps paragraph above). So whatever unpacks an update file isn't in either half of the release, as far as those searches go.

### Where the parts live

U-Boot's files for Dione (`include/configs/dione.h` and `board/pioneer/dione/iauto_dione.h`) give the layout. The second is marked "Copyright @ 2014 Suntec Software(Shanghai) Co., Ltd.", and its settings are all named `IAUTO`.

| Where | What | Slot |
|---|---|---|
| SPI NOR flash | U-Boot, side A and side B | from `0x10000` and from `0xB0000` |
| SPI NOR flash | U-Boot's saved settings | `0x150000`, 64 KiB |
| SPI NOR flash | the boot record, copy A and copy B | `0x180000` and `0x1C0000`, 512 bytes each |
| eMMC | kernel A and kernel B | `0x02000000` and `0x02600000`, 6 MB at most |
| eMMC | ramdisk A and ramdisk B | `0x02C00000` and `0x04600000`, 26 MB at most |

- Everything comes in an A and a B copy, as Keen Lab found on the Lexus unit.
- The boot record (`lib/iauto_bootcmd.c`) is guarded by a CRC-32. It holds the boot mode (normal, update, test mode or user update), the quick-boot mode (normal, snapshot boot, create snapshot or learning), and which side is live for the kernel, the ramdisk, the snapshot, the system, a "SubMicon" and "VR data". The Camry update file's voice part, `EXTVDATA`, has settings paths like `/data/vr/data` ([updates](updates.md#inside-one-update-file)), so "VR data" is probably that voice data. U-Boot's own code, read on 25 Nov 2026, shows CRC checks and no signature check:
  - **No signed-image code.** This U-Boot is 2013.01.01. A search of its tree for FIT-signature, RSA and secure-boot names found only `doc/README.mpc85xx`, which is about another chip, and `secure_boot_cmd` in `common/main.c`. That function only locks the command line, and it's built only with `CONFIG_OF_CONTROL`, which none of the board configs sets.
  - **CRCs on the kernel image.** `bootm` is given a kernel and a ramdisk, and the code reads a legacy-format image header (`ih_size`) from the eMMC. For a legacy kernel image `bootm` always checks the header's CRC-32, and checks the data CRC-32 unless a `verify` setting is present and isn't a yes. Dione's files don't set one, and the settings saved in flash aren't in the release. The ramdisk's path wasn't read.
  - **What this doesn't show.** It's the 2017 U-Boot source. It doesn't show what the shipped U-Boot does, what the quick-boot code in flash checks, or whether the update program or the chip's boot ROM checks a signature.
- The flash chip is named in a comment: S25FL164K, with 64 KiB sectors. By its part number that's a 64-megabit chip, which is 8 MB, the size Keen Lab found.
- The update file's numbers fit these slots. `KERNEL` is about 3.7 MB and `RAMDISK` about 10.4 MB. `UBOOT` is 651,776 bytes, which is `0x9F200`, just under the `0xA0000` between the start of U-Boot's side A and side B. Each side also holds a quick-boot "BIOS" and "handler" at fixed offsets, so `UBOOT` may be one whole side. That last step is a guess from the arithmetic.
- Dione's device tree gives 1013 MiB of memory, keeps 16 MB back for an audio signal processor, and names three sound chips: an Asahi Kasei AK7738, an NXP Dirana3 and a Pioneer `x8107`.

### Other parts of Pioneer's layer

Going by each recipe's own description:

- `sliptty`: "PIONEER Slip TTY driver", three kernel modules.
- `xtensa-hifi`: "TATA xtensa hifi driver". The unit's own list has an "xtensa proxy-driver" ([software-information](software-information.md)).
- USB modules marked UQUEST: a host NCM driver, an NCM gadget driver, a "VUC/NCM composite" driver and an "HSML" driver.
- The kernel tree also has `drivers/usb/class/dcm-acm.c`, a changed copy of the stock USB modem driver, and a folder named `iAuto_crash_dump`.

### The same release at two more addresses

Pioneer's site answers at `/car2/nt/0001/` and `/car2/nt/0002/` as well as the `/0003/` on the Corolla's screen. Checked on 25 Nov 2026 by the sizes and tags the server reports, without downloading:

- `PF.zip` is the same file at all three: 625,530,194 bytes and the same tag.
- `0001` lists the same two sets as `0003`, and its `App.zip` is the same file. Its `App_v2.zip` is the same size as `0003`'s but carries a different tag.
- `0002` lists only the "Version 1.000 or later" set, and its `App.zip` is a different file (505,686,446 bytes).
- Every file was last changed on 15 Feb 2021.

So one platform archive sits behind at least three of Pioneer's source pages. Which products `0001` and `0002` belong to isn't known.

## How each part is known

The grades are the four that [sources](sources.md) defines. A part that mixes two has a row for each.

| Part of this page | Grade | Rests on |
|---|---|---|
| That Toyota adopted AGL, and the 2018 Camry came first | Read in a document | the Linux Foundation's announcement of 31 May 2017; it states plans, and Toyota's own words weren't read |
| That Entune 3.0 is AGL-based and earlier Entune ran QNX | Secondhand | Wikipedia's Entune page |
| AGL's licences (`meta-agl`, three apps, 209 projects) | Read in a document | AGL's own `LICENSE` files and Gerrit's list; three apps are a sample, not a survey |
| What those licences mean for a head unit | Worked out | the licence files above; the page gives no further source for the step from them to the head unit |
| The Android Camry unit | Read in a document | one developer's notes on the DiPlay-Pioneer repo, about the unit it was tested on; nothing in them was checked here |
| What Keen Lab found in the Lexus NX300 | Read in a document | Keen Lab's write-up of its own teardown; it's a relative, not the Corolla |
| Toyota's reply to Keen Lab | Read in a document | Toyota's own statement |
| Which Camry and Sienna units had the Bluetooth flaw | Secondhand | a Japanese advisory relaying the affected models; Toyota's own list wasn't read |
| That the bulletins' DCU and MEU and an update file's parts line up with Keen's layout | Worked out | the bulletins, one update file and Keen's write-up; the page says `SNAPSHOT` is "most likely" the same kind of image |
| That no fuller Keen report appeared | Worked out | one web search on 25 Nov 2026, which proves nothing either way |
| Toyota's licence on open source parts | Read in a document | section 5 of Toyota's vehicle software licence |
| That no public Toyota source for these units was found | Worked out | one web search on 24 Nov 2026 |
| Panasonic's source pages under `car.panasonic.jp/oss/` | Read in a document | one page opened on 25 Nov 2026; the page gives no entry in sources for it |
| The DENSO pointers in two Toyota manuals | Read in a document | OM0E140U and OM62086U, by page; the addresses weren't requested |
| What the DENSO `ivi/toyota`, `ivi/tmot` and `tm/toyota` pages list | Read in a document | pastes of page text and saved files, not fetched; links weren't seen, and the `tm/toyota` page text wasn't pasted |
| What is inside DENSO's archives and licence lists | Read in a document | the files themselves, read and never run; upstream tarballs weren't opened |
| What platform each DENSO set is, which entry it belongs to, and how it relates to Entune 3.0 | Worked out | file names, patch names and counts; the pages don't say which entry a file belongs to |
| Denso-Ten's `oem/17`, `14f` and `gi3` pages | Read in a document | the pages and the files in them; `14f` only by file list and four members, `gi3` only by licence lists; that Fujitsu Ten became Denso-Ten is marked general knowledge |
| That `17CY` is a label more than one maker carries, and that `gi3` is the nearest to Pioneer's release | Worked out | strings in Denso-Ten's and Pioneer's files; nothing read ties either to a Toyota unit |
| The software information item in a 2018 manual | Read in a document | OM52L19U, page 42 of the PDF; which car it's for wasn't read |
| What the 2020 Corolla's Software Information screen says | Seen on a real unit | one 2020 Corolla's Audio unit; this page doesn't say whose car, and the screen is in [software-information](software-information.md) |
| Pioneer's file list, boards, tarballs, ReadMe and apps archives | Read in a document | Pioneer's own source release, read and never run |
| The kernel settings, the Android drivers, SELinux and the `.kwi` search results | Read in a document | the settings files and searches in that release |
| That the release isn't AGL's own distribution | Worked out | no AGL word in the release and the security settings; the page says AGL code could still sit elsewhere in the shipped system |
| The branch names in the `FETCH_HEAD` files | Read in a document | five library folders in the apps archives; they are labels, not code |
| That those branch names fit the `17` in the Model IDs | Worked out | the page itself calls this reading, not a stated link |
| Which board the Corolla's Audio unit is | Worked out | the kernel image size, the Wi-Fi driver and the `7794` lid; the page says "probably" and not proof |
| What the boot files and flash layout say, and the U-Boot reading | Read in a document | Pioneer's 2017 U-Boot source; it doesn't show what the shipped U-Boot checks |
| That the update file's sizes fit those slots, and that `UBOOT` may be one whole side | Worked out | the arithmetic; the page calls the last step a guess |
| That `SNAPSHOT` is a quick-boot image | Worked out | `snapshot-module`, `imgutil` and a U-Boot comment in the release, tied to the update file's part by name |
| The other parts of Pioneer's layer | Read in a document | each recipe's own description |
| That one platform archive sits behind three of Pioneer's pages | Worked out | sizes and tags the server reports; nothing was downloaded |
