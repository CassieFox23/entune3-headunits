# Related projects and leads

A GitHub search and a few web searches on 24 and 25 Nov 2026 found no public project that roots an Entune 3.0 unit or dumps its firmware. These are the closest things.

## Toyota head units

- [**Keen Security Lab's Lexus assessment**](https://keenlab.tencent.com/en/2020/03/30/Tencent-Keen-Security-Lab-Experimental-Security-Assessment-on-Lexus-Cars/) (2020): a teardown and a Bluetooth root of the head unit in a 2017 Lexus NX300. It's the closest public look inside a Toyota unit of this era, with no code or firmware published. See [software](software.md#inside-a-related-unit).
- [**DiPlay-Pioneer**](https://github.com/gggggggg9910/DiPlay-Pioneer): CarPlay for Pioneer-built Toyota head units, tested on one 8th-gen Camry that runs Android 7.1.2. See [software](software.md#an-android-exception). It's a GPL-3.0 adaptation of [DiPlay](https://github.com/shihabal3amri/DiPlay), a CarPlay receiver for Android head units.
- **"Tuning Entune: Exploiting hidden features of your car's computer"**, a talk at Texas Cyber Summit 2019 on reverse engineering Entune. Only a [listing](https://infocondb.org/con/texas-cyber-summit/texas-cyber-summit-2019/ch-2028-tuning-entuner-exploiting-hidden-features-of-your-cars-computer) turned up in search, and the page timed out when opened, so whether slides or a video exist is unknown.

## Pioneer aftermarket head units

The Corolla's unit is Pioneer-built, and Pioneer's own aftermarket NEX head units are the unlocked relative: their firmware is public and openable, where the Corolla's `.kwi` isn't.

- [**pioneer-firmware**](https://github.com/LennartF22/pioneer-firmware) rebuilds the SD-card image for 2018–2019 Pioneer AVH and AVIC units from a firmware update package. Read on 25 Nov 2026 by cloning it and reading the code; nothing was run.
  - The update packages are free public ZIPs on Pioneer's own CDN (`pioneer03.s3.amazonaws.com`), linked straight from the repo's README — no VIN, no login.
  - Inside are `.PRG` files, each a 512-byte header followed by raw content, some of it Android sparse images that `simg2img` turns into ext4. The builder (`builder.py`) has **no decryption step at all** — so this firmware isn't locked the way the `.kwi`'s system half is.
  - The platform is an **i.MX 6 SoC running Android**, not the Corolla unit's Renesas R-Car with plain Linux ([software](software.md#pioneers-source-release)) — a cousin, not a twin. But both carry a SNAPSHOT quick-boot (the aftermarket name for it is "Warp!!", by Lineo), which echoes the `SNAPSHOT` part in the `.kwi`.
  - The README also documents a debug menu, ADB, a setuid root-shell, the serial pinout, and the SD card's CMD42 password lock (passwords included). It notes buyers can request the GPL parts' source from Pioneer — the same open-source route the Corolla unit's own screen points to.

## Other Toyota firmware, reverse-engineered

Neither of these is a head unit, and neither touches the `.kwi` format, but they show what else is known about how Toyota protects its firmware.

- A 2020 write-up on Habr ([RUVDS.com, 2020](https://habr.com/ru/companies/ruvds/articles/513036/)) reverse-engineered the obfuscation on a Toyota **ECU calibration** file (its header reads `CALIBRATION`, `Format Version=4`, for a GUN1 Hilux with 1GD/2GD diesel engines). The scheme was a reversible per-nibble scramble and substitution — not XOR, not a real cipher — with some sections compressed in LZF (the `ZV` signature). It was breakable because equal input blocks produced equal output blocks. That does **not** carry over to the Corolla's `.kwi`: its system payload has no repeated 16-byte blocks at all ([updates](updates.md#the-corollas-own-file)), so it isn't that kind of weak scheme.
- [**optskug/docs**](https://github.com/optskug/docs) collects the openpilot community's work on Toyota's **SecOC / ECU Security Key**. That's about the steering and driver-assist ECUs, not the head unit, and as its `auth_not_enc.md` note puts it, the protection there is message *authentication*, not encryption — the data is readable, it just can't be forged. Here only as the nearest active Toyota firmware-RE effort.

## Other brands, for how it's done

- [**HKG_Gen5W_ReverseEngineer**](https://github.com/cantcs/HKG_Gen5W_ReverseEngineer): reverse engineering Hyundai, Kia and Genesis Gen5W firmware.
- [**subaru-starlink-research**](https://github.com/sgayou/subaru-starlink-research): persistent root code execution on Subaru's StarLink head unit.

## Wireless CarPlay and Android Auto dongles

Many of these units have wired CarPlay, which is what Carlinkit-style dongles plug into. The 2018 Camry and Sienna units got it in the Phase 3 update (see [updates](updates.md#warnings-in-the-bulletins)), and later bulletins list CarPlay fixes for 2018–2021 units. [ludwig-v's reverse-engineering repo](https://github.com/ludwig-v/wireless-carplay-dongle-reverse-engineering) covers them:

- The Carlinkit **4.0** runs software called **U2AW**. It needs a car with factory wired CarPlay, and gives wireless CarPlay plus wireless Android Auto.
- Inside is a Freescale i.MX6 UltraLite.
- With its custom firmware you can install Dropbear (SSH) and get root on the dongle.

That's the dongle, not the head unit, but it's the part of this setup that's already open.
