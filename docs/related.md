# Related projects and leads

A GitHub search and a few web searches on 24 and 25 Nov 2026 found no public project that roots an Entune 3.0 unit or dumps its firmware. These are the closest things.

## Toyota head units

- [**Keen Security Lab's Lexus assessment**](https://keenlab.tencent.com/en/2020/03/30/Tencent-Keen-Security-Lab-Experimental-Security-Assessment-on-Lexus-Cars/) (2020): a teardown and a Bluetooth root of the head unit in a 2017 Lexus NX300. It's the closest public look inside a Toyota unit of this era, with no code or firmware published. See [software](software.md#inside-a-related-unit).
- [**DiPlay-Pioneer**](https://github.com/gggggggg9910/DiPlay-Pioneer): CarPlay for Pioneer-built Toyota head units, tested on one 8th-gen Camry that runs Android 7.1.2. See [software](software.md#an-android-exception). It's a GPL-3.0 adaptation of [DiPlay](https://github.com/shihabal3amri/DiPlay), a CarPlay receiver for Android head units.
- **"Tuning Entune: Exploiting hidden features of your car's computer"**, a 60-minute talk by Dan Zentner at Texas Cyber Summit 2019, on 11 Oct 2019. Its [listing](https://infocondb.org/con/texas-cyber-summit/texas-cyber-summit-2019/ch-2028-tuning-entuner-exploiting-hidden-features-of-your-cars-computer) says it presents "the results of our extensive reverse engineering effort on the Toyota Entune infotainment system". It doesn't say which Entune. The listing timed out when opened directly, so this is from the Internet Archive's copy of 10 June 2026. Neither it nor the conference's schedule page links slides or a video, and two searches found none.
- [**Toyota's Global Infotainment System Portal**](https://www.global-infotainment-system-toyota.com/en/oss/index.html): a different head unit family from Entune 3.0. Nothing read there names Entune. The portal is for Toyota's "Display Audio", and is copyright Toyota Kirloskar Motor and Toyota Tsusho. The one manual opened, `82t-t-d-7in-en_1.0.pdf`, describes a 7-inch screen, and its certification section names Faurecia Clarion Electronics as the developer, model `77S0/55T0`. The portal offers a manual per model code, and the others weren't opened. A unit is picked by its model code, the first four characters of "System Version". The open source page offers three downloads: a licence zip (217 licence texts, with package names such as `linux-telechips`, `weston` and `systemd`), an empty zip for seven of the nine `82T` codes in its dropdown, and a source zip for `76T8`, `76TQ` and `76TR`. That source zip's own index page says its parts are in "2022 global Suzuki models", and its kernel is Linux 3.18.24 with `tcc8971` device trees, against the 3.10 kernel on Pioneer's Renesas boards ([software](software.md#pioneers-source-release)). Which cars carry this family isn't known, and nothing read here ties it to a US car. No zip is in this repo. See [sources](sources.md#toyota-pages).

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
