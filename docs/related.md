# Related projects and leads

A GitHub search and a few web searches on 24 and 25 Nov 2026 found no public project that roots an Entune 3.0 unit or dumps its firmware. These are the closest things.

## Toyota head units

- [**Keen Security Lab's Lexus assessment**](https://keenlab.tencent.com/en/2020/03/30/Tencent-Keen-Security-Lab-Experimental-Security-Assessment-on-Lexus-Cars/) (2020): a teardown and a Bluetooth root of the head unit in a 2017 Lexus NX300. It's the closest public look inside a Toyota unit of this era, with no code or firmware published. See [software](software.md#inside-a-related-unit).
- [**DiPlay-Pioneer**](https://github.com/gggggggg9910/DiPlay-Pioneer): CarPlay for Pioneer-built Toyota head units, tested on one 8th-gen Camry that runs Android 7.1.2. See [software](software.md#an-android-exception). It's a GPL-3.0 adaptation of [DiPlay](https://github.com/shihabal3amri/DiPlay), a CarPlay receiver for Android head units.
- **"Tuning Entune: Exploiting hidden features of your car's computer"**, a 60-minute talk by Dan Zentner at Texas Cyber Summit 2019, on 11 Oct 2019. Its [listing](https://infocondb.org/con/texas-cyber-summit/texas-cyber-summit-2019/ch-2028-tuning-entuner-exploiting-hidden-features-of-your-cars-computer) says it presents "the results of our extensive reverse engineering effort on the Toyota Entune infotainment system". It doesn't say which Entune. The listing timed out when opened directly, so this is from the Internet Archive's copy of 10 June 2026. Neither it nor the conference's schedule page links slides or a video, and two searches found none.
- [**Toyota's Global Infotainment System Portal**](https://www.global-infotainment-system-toyota.com/en/oss/index.html): a different head unit family from Entune 3.0. Nothing read there names Entune. The portal is for Toyota's "Display Audio", and is copyright Toyota Kirloskar Motor and Toyota Tsusho. The one manual opened, `82t-t-d-7in-en_1.0.pdf`, describes a 7-inch screen, and its certification section names Faurecia Clarion Electronics as the developer, model `77S0/55T0`. The portal offers a manual per model code, and the others weren't opened. A unit is picked by its model code, the first four characters of "System Version". The open source page offers three downloads: a licence zip (217 licence texts, with package names such as `linux-telechips`, `weston` and `systemd`), an empty zip for seven of the nine `82T` codes in its dropdown, and a source zip for `76T8`, `76TQ` and `76TR`. That source zip's own index page says its parts are in "2022 global Suzuki models", and its kernel is Linux 3.18.24 with `tcc8971` device trees, against the 3.10 kernel on Pioneer's Renesas boards ([software](software.md#pioneers-source-release)). Which cars carry this family isn't known, and nothing read here ties it to a US car. No zip is in this repo. See [sources](sources.md#toyota-pages).
- **Toyota Touch 2, the European line.** In Europe Toyota's head units go by other names: Toyota Touch & Go, then Toyota Touch 2. Whether any of it shares hardware or software with Entune 3.0 isn't known.
  - A trade report from September 2011 says Harman "has developed the Toyota Touch & Go and Toyota Touch & Go Plus multimedia systems" with Toyota, first for European models "including the all new Yaris" ([Electronic Specifier, 2011](https://www.electronicspecifier.com/?p=131025)).
  - Toyota UK's [2015 guide](https://mag.toyota.co.uk/toyota-touch-2-faq/) gives three tiers: Touch 2, "the latest generation of our basic multimedia system"; Touch 2 with Go, which adds satellite navigation; and Touch 2 with Go Plus, with 3D city models, a text-to-speech readout and Wi-Fi. Its [March 2016 release](https://media.toyota.co.uk/toyota-touch-2-with-go/) describes a software upgrade for Touch 2 with Go, with TomTom traffic and Google Street View.
  - Harman's own EU radio declarations for Toyota are public, and three were read: a "Media extension unit with GPS" ([model "HM Extension Unit"](https://www.harman.com/Compliance/TOYOTA%20%E2%80%93%20CY17%20HM%20Extension%20Unit%20%E2%80%93%20EU%20DoC%20%28all%20EU%20languages%20+%207%29_2021-11-30.pdf), 30 November 2021, with `CY17` only in its file name and PDF title), and two whole head units, ["CY20 DA LOWER"](https://www.harman.com/Compliance/DoC-RED_TOYOTA%20CY20_DA%20LOWER_multi-L_2022-02-22b.pdf) (22 February 2022) and ["23MM EU T0 LOWER"](https://www.harman.com/Compliance/TOYOTA%20-%2023MM%20EU%20T0%20LOWER%20-%20EU%20DoC.pdf) (12 July 2023). None of the three names a Toyota system or a car, so which cars carry them isn't known.
  - Who builds the unit in a 2019 European Corolla comes secondhand, from a German owners' forum where an owner lists Toyota Motor Europe's service bulletins. By that forum's own [guide](https://www.toyota-corolla-forum.de/forum/thread/129-navigationssoftware-update-der-multimedia-extension-unit/) the bulletins are on Toyota-Tech.eu, behind an account and a subscription, and they weren't read.
  - One post quotes bulletin BE-00200T-TME, "Toyota Touch 2 (MM17) - Software fixes for DCU (Panasonic) - Running Change 1": it is for "the Display Control Unit (DCU) of Toyota CY17 Multimedia (MM17) systems (Commercial name: Toyota Touch 2) made by Panasonic" ([forum post, 2019](https://www.toyota-corolla-forum.de/forum/thread/129-navigationssoftware-update-der-multimedia-extension-unit/?pageNo=6)). That wording may cover only the Panasonic-built units, so it doesn't say who builds the units in other cars.
  - The [bulletin list](https://www.toyota-corolla-forum.de/forum/thread/135-software-kartenupdates-f%C3%BCr-die-meu-dcu-des-toyota-corolla-mm17-mm19/) gives the navigation box, the MEU, its own bulletins, and one title names "(Panasonic, Harman)" together, which fits Harman's extension unit above. It puts MM17 in 2019 model year Corollas and MM19 in 2020 ones.
  - An owner there posted the IDs read from a car after the retrofit, `17TDT1EU-DA31` and `17TMT2EU-FA10` ([forum, 2021](https://www.toyota-corolla-forum.de/forum/thread/48-apple-car-play-und-android-auto-per-sw-update/?pageNo=116)), and the list's own example of a DCU's ID is `17TDT1EU-DA01`. That is the pattern the US units use, with the `DA` that the US bulletins give Panasonic ([who built it](identify.md#who-built-it)), and DCU and MEU are the two names Toyota's Entune 3.0 bulletins use ([software](software.md#inside-a-related-unit)).
  - So by its names and IDs alone, the Corolla's Touch 2 of that year looks like a close relative of Entune 3.0, from a different maker than the US Corolla's Pioneer unit. What software it runs wasn't found, and nothing read says it is Automotive Grade Linux.
  - See [Toyota pages](sources.md#toyota-pages) and [other pages](sources.md#other-pages).
- **Android Auto added after sale, in the UK and Australia.** A US 2020 Corolla left the factory without Android Auto ([identify](identify.md#2021-corolla)). Two other markets added it to cars already sold.
  - [Toyota UK](https://mag.toyota.co.uk/toyota-apple-carplay-and-android-auto-upgrade/) says owners of Corolla and RAV4 models built since 2019 "now have the possibility of an upgrade to their Toyota Touch 2 multimedia system to include Apple CarPlay and Android Auto mobile integration", done at a Toyota centre. Its list is the "MY19 Corolla in all body styles and grades" and the "MY19 and MY20 RAV4 all grades excluding Icon". Its footnote says cars with Toyota's "enhanced multimedia system", standard "since the 2020 model year" depending on vehicle and specification, always have both.
  - In replies under that page, Toyota UK wrote on 21 April 2023 that customers who want the retrofit "are getting extra equipment". That reads like a new part, though it doesn't say what is fitted. Asked on 12 May 2023 why Corollas built in 2018 were left out, it wrote that it had "no information on introducing retrofit for this vehicle", that specifications take in "the demands of each market", and that "licensing for third party products such as Apple CarPlay and Android auto can be complex issues". That answer is Toyota UK's, about its own retrofit, and says nothing about US cars.
  - [Toyota Australia's notice](https://www.toyota.com.au/news/toyota-introduces-apple-carplay-android-auto-on-select-vehicles) of 1 November 2019 offered both as a dealer retrofit, free for owners of "the all-new HiAce and RAV4" and 199 Australian dollars for the "latest generation Camry, Corolla hatch, and recently upgraded Prius".
  - [GoAuto](https://goauto.com.au/news/toyota/toyota-offers-apple-carplay-android-auto-retrofit/2019-11-01/80597.html) gives the cut-offs: Corolla from 15 August 2018, Camry from 21 November 2017, Prius from 12 March 2019, RAV4 from 8 May 2019 and HiAce from 28 May 2019. It says the retrofit comes "with an upgrade of the Japanese brand's latest-generation infotainment system required". Neither says whether that is software alone or a new part, and neither names who builds those units.
  - For Europe, the German owners' forum's [bulletin list](https://www.toyota-corolla-forum.de/forum/thread/135-software-kartenupdates-f%C3%BCr-die-meu-dcu-des-toyota-corolla-mm17-mm19/) has Toyota Motor Europe's bulletin BE-00439T-TME, listed with a release date of 21 September 2020 and titled "Toyota RAV4 mit Navigationssystem, Corolla SD/HB/HB/W mit und ohne Navigationssystem (Panasonic, Harman) 19MM Retrofit", with Apple CarPlay and Android Auto as what it adds to Corollas with MM17. Owners there call it a software upgrade loaded from USB ([forum, 2021](https://www.toyota-corolla-forum.de/forum/thread/48-apple-car-play-und-android-auto-per-sw-update/?pageNo=116)), which doesn't sit easily with Toyota UK's "extra equipment". The bulletin itself wasn't read, so that stays open.
  - Nothing read here offers either upgrade to a US car, and no Toyota statement on why the US 2020 units got no such update was found.
  - See [Toyota pages](sources.md#toyota-pages) and [other pages](sources.md#other-pages).

## Pioneer aftermarket head units

The Corolla's unit is Pioneer-built, and some of Pioneer's own aftermarket head units are the more open relative: the 2018–2019 AVH and AVIC firmware is public and mostly in the clear, where the Corolla's `.kwi` isn't. A newer unit's update is encrypted (below).

- [**pioneer-firmware**](https://github.com/LennartF22/pioneer-firmware) rebuilds the SD-card image for 2018–2019 Pioneer AVH and AVIC units from a firmware update package. Read on 25 Nov 2026 by cloning it and reading the code; nothing was run.
  - The update packages are free public ZIPs on Pioneer's own CDN (`pioneer03.s3.amazonaws.com`), linked straight from the repo's README. No VIN, no login.
  - Inside are `.PRG` files, each a 512-byte header followed by raw content, some of it Android sparse images that `simg2img` turns into ext4. The builder (`builder.py`) has **no decryption step at all**, so the parts it uses aren't locked the way the `.kwi`'s system half is.
  - The platform is an **i.MX 6 SoC running Android**, not the Corolla unit's Renesas R-Car with plain Linux ([software](software.md#pioneers-source-release)). It's a cousin, not a twin. But both carry a SNAPSHOT quick-boot (the aftermarket name for it is "Warp!!", by Lineo), which echoes the `SNAPSHOT` part in the `.kwi`.
  - The README also documents a debug menu, ADB, a setuid root-shell, the serial pinout, and the SD card's CMD42 password lock (passwords included). It notes buyers can request the GPL parts' source from Pioneer. That's the same open-source route the Corolla unit's own screen points to.
- **One of those packages, checked here.** `AVH-Z9200BT_DAB_FW_Ver_107.zip` (307,789,194 bytes) was downloaded from Pioneer's address on 25 Nov 2026 and read in place, without unpacking or running anything.
  - It holds eleven `.PRG` parts, each with a small `.VER` file beside it. Nine start with the bytes `A5 5A 5A A5` and carry their own name in a 512-byte header, as the tool describes.
  - After the header, the boot part and two recovery parts are Android boot images, and the platform and user data parts are Android sparse images. There's a 268 MB `SNAPSHOT` part too.
  - Two small parts, in the `DTV` and `WWR` folders, have no such header and look random all the way through. So most of the package is in the clear, but not every part.
- **Zero Day Initiative on the DMH-WT7600NEX** ([post](https://www.thezdi.com/blog/2025/1/16/looking-at-the-attack-surfaces-of-the-pioneer-dmh-wt7600nex-ivi), 20 January 2025): a newer aftermarket Pioneer unit, taken apart ahead of a hacking contest.
  - Its update package is encrypted, so the team read the unit's 8 GB eMMC chip in place instead. They found two sets of boot images, a 3.18.24 kernel, and a Linux system with "none of typical Android infrastructure".
  - The unit's own software then gave them the update format: a `0x100`-byte header with the sizes, version and model; a `0x100`-byte RSA signature over that header; a second `0x100`-byte RSA block that carries an AES-256 key; then the data, encrypted with AES-256 in CBC mode, which decrypts to a gzip file.
  - That outline is close to a `.kwi`'s: a plain header with the model and version, a 256-byte block, then data whose length is a multiple of 16 bytes with no repeated blocks ([updates](updates.md#the-header-byte-by-byte)). A `.kwi` has one 256-byte block where this format has two. A shared outline doesn't make it the same scheme, and nothing from this post was tried on a `.kwi`.
  - It's also the same lesson as Keen Lab's: the software came off the unit's own storage, not out of the update file ([updates](updates.md#what-the-encryption-protects)).
- **fail0verflow, "Enhancing the AVIC-5000NEX"** ([post](https://fail0verflow.com/blog/2014/enhancing-the-avic-5000nex/), 12 May 2014): an older aftermarket Pioneer unit on a Freescale i.MX6 chip, running Android. Its software sits on an internal microSD card locked with a card password, and the post is about getting that card read.

## Other Toyota firmware, reverse-engineered

Neither of these is a head unit, and neither touches the `.kwi` format, but they show what else is known about how Toyota protects its firmware.

- A 2020 write-up on Habr ([RUVDS.com, 2020](https://habr.com/ru/companies/ruvds/articles/513036/)) reverse-engineered the obfuscation on a Toyota **ECU calibration** file (its header reads `CALIBRATION`, `Format Version=4`, for a GUN1 Hilux with 1GD/2GD diesel engines). The scheme was a reversible per-nibble scramble and substitution (not XOR, not a real cipher), with some sections compressed in LZF (the `ZV` signature). It was breakable because equal input blocks produced equal output blocks. That does **not** carry over to the Corolla's `.kwi`: its system payload has no repeated 16-byte blocks at all ([updates](updates.md#the-corollas-own-file)), so it isn't that kind of weak scheme.
- [**optskug/docs**](https://github.com/optskug/docs) collects the openpilot community's work on Toyota's **SecOC / ECU Security Key**. That's about the steering and driver-assist ECUs, not the head unit, and as its `auth_not_enc.md` note puts it, the protection there is message *authentication*, not encryption. The data is readable, it just can't be forged. Here only as the nearest active Toyota firmware-RE effort.

## Other brands, for how it's done

- [**HKG_Gen5W_ReverseEngineer**](https://github.com/cantcs/HKG_Gen5W_ReverseEngineer): reverse engineering Hyundai, Kia and Genesis Gen5W firmware.
- [**subaru-starlink-research**](https://github.com/sgayou/subaru-starlink-research): persistent root code execution on Subaru's StarLink head unit.

## Wireless CarPlay and Android Auto dongles

Many of these units have wired CarPlay, which is what Carlinkit-style dongles plug into. The 2018 Camry and Sienna units got it in the Phase 3 update (see [updates](updates.md#warnings-in-the-bulletins)), and later bulletins list CarPlay fixes for 2018–2021 units. [ludwig-v's reverse-engineering repo](https://github.com/ludwig-v/wireless-carplay-dongle-reverse-engineering) covers them:

- The Carlinkit **4.0** runs software called **U2AW**. It needs a car with factory wired CarPlay, and gives wireless CarPlay plus wireless Android Auto.
- Inside is a Freescale i.MX6 UltraLite.
- With its custom firmware you can install Dropbear (SSH) and get root on the dongle.

That's the dongle, not the head unit, but it's the part of this setup that's already open.

## How each part is known

The grades are the four that [sources](sources.md) defines. A part that mixes two has a row for each.

| Part of this page | Grade | Rests on |
|---|---|---|
| That no public project roots an Entune 3.0 unit or dumps its firmware | Worked out | a GitHub search and a few web searches on 24 and 25 Nov 2026, which show only that none turned up |
| What Keen Security Lab's Lexus assessment covers | Read in a document | the lab's write-up of its own teardown |
| What DiPlay-Pioneer and its parent project are | Read in a document | the repos' own descriptions; the page doesn't say the Camry test was repeated here |
| The "Tuning Entune" talk | Read in a document | the conference listing, read from the Internet Archive's copy; the talk itself wasn't seen, and the slides and video weren't found |
| Toyota's Global Infotainment System Portal, its manual and its downloads | Read in a document | the portal, the one manual opened and the zips, read in a scratch folder |
| That the portal's family is a different one, and which cars carry it | Worked out | what the portal says; the page says nothing read ties it to a US car |
| What Harman and Toyota UK say about Touch & Go and Touch 2 | Read in a document | Toyota UK's guide and release, and Harman's three declarations |
| The 2011 Harman partnership | Secondhand | a trade report |
| Who builds the unit in a 2019 European Corolla, the bulletin titles and the IDs | Secondhand | a German owners' forum quoting Toyota Motor Europe's bulletins; the bulletins were behind a subscription and weren't read |
| That the European Corolla's Touch 2 looks like a close relative of Entune 3.0 | Worked out | the names and IDs alone; what software it runs wasn't found |
| What Toyota UK says about its CarPlay and Android Auto retrofit, and its replies | Read in a document | Toyota UK's page and its two signed replies |
| What Toyota Australia's notice offers | Read in a document | the notice, read from the repo's owner's copy |
| The Australian cut-off dates | Secondhand | GoAuto's news story |
| Whether the retrofit is software or a new part | Worked out | the forum's reports against Toyota UK's "extra equipment"; the bulletin wasn't read, so it stays open |
| What the `pioneer-firmware` repo says and does | Read in a document | its code and README, read on 25 Nov 2026 without running anything |
| That the aftermarket platform is a cousin, not a twin, of the Corolla's | Worked out | the repo and the Pioneer source release set against the `.kwi` |
| What the downloaded `AVH-Z9200BT` package holds | Read in a document | the file's own layout, read in place without unpacking or running it |
| That most of that package is in the clear, but not every part | Worked out | the headers read and the two parts that look random |
| What the Zero Day Initiative says about the DMH-WT7600NEX | Read in a document | the team's write-up of its own work |
| That its update format has the same outline as a `.kwi` | Worked out | setting the write-up beside the header read in [updates](updates.md); nothing from it was tried on a `.kwi` |
| What fail0verflow says about the AVIC-5000NEX | Read in a document | the post |
| The Habr write-up of a Toyota ECU calibration file | Read in a document | the article, about its authors' own work |
| That its method doesn't apply to the Corolla's `.kwi` | Worked out | the article against the repeated-block count in [updates](updates.md) |
| What optskug/docs holds | Read in a document | the repo's own notes |
| The other brands' repos | Read in a document | the repos' own descriptions; the page doesn't say how much of either was read |
| The wireless dongle repo | Read in a document | the repo's own README |
| That the 2018 Camry and Sienna got CarPlay in the Phase 3 update | Read in a document | the bulletin T-SB-0044-20, through [updates](updates.md) |
