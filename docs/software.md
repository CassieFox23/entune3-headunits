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

**Open question:** do the US Entune 3.0 units, Pioneer ones especially, run AGL or Android?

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

Keen wrote that a full report would follow in 2021. Whether it came out wasn't checked.

## Open source notices

Linux and many of the parts around it are GPL-licensed, so a car that ships them owes buyers the source for those parts. Toyota's [vehicle software licence](https://www.toyota.com/content/dam/toyota/privacyvts/pdf/vehicle-software-end-user-license-agreement.pdf), section 5, says the vehicle "may contain free/open source software", and that more information on it "is provided via the Additional Terms – typically, in your Vehicle's Owner's Manual(s)".

No public download of Toyota's source for these head units turned up in a search on 24 Nov 2026. That doesn't mean there isn't one.

**A lead: the software information screen.** A Toyota multimedia owner's manual from 2018 ([OM52L19U](https://assets.sia.toyota.com/publications/en/omnav-s/OM52L19U/pdf/OM52L19U.pdf), page 42 of the PDF) lists the General settings items. Near the one for updating software versions is this:

> Select to display the software information. Notices related to third party software used in this product are enlisted. (This includes instructions for obtaining such software, where applicable.)

So the head unit itself should say how to get the open source parts, somewhere under Menu → Setup → General. The manual's text doesn't give the button's exact label, which car the manual is for wasn't read, and the screen hasn't been checked on a Corolla yet.
