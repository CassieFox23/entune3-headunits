# Related projects and leads

A GitHub search and a few web searches on 24 Nov 2026 found no public project that roots an Entune 3.0 unit or dumps its firmware. These are the closest things.

## Toyota head units

- [**Keen Security Lab's Lexus assessment**](https://keenlab.tencent.com/en/2020/03/30/Tencent-Keen-Security-Lab-Experimental-Security-Assessment-on-Lexus-Cars/) (2020): a teardown and a Bluetooth root of the head unit in a 2017 Lexus NX300. It's the closest public look inside a Toyota unit of this era, with no code or firmware published. See [software](software.md#inside-a-related-unit).
- [**DiPlay-Pioneer**](https://github.com/gggggggg9910/DiPlay-Pioneer): CarPlay for Pioneer-built Toyota head units, tested on one 8th-gen Camry that runs Android 7.1.2. See [software](software.md#an-android-exception). It's a GPL-3.0 adaptation of [DiPlay](https://github.com/shihabal3amri/DiPlay), a CarPlay receiver for Android head units.
- **"Tuning Entune: Exploiting hidden features of your car's computer"**, a talk at Texas Cyber Summit 2019 on reverse engineering Entune. Only a [listing](https://infocondb.org/con/texas-cyber-summit/texas-cyber-summit-2019/ch-2028-tuning-entuner-exploiting-hidden-features-of-your-cars-computer) turned up in search, and the page timed out when opened, so whether slides or a video exist is unknown.

## Other brands, for how it's done

- [**HKG_Gen5W_ReverseEngineer**](https://github.com/cantcs/HKG_Gen5W_ReverseEngineer): reverse engineering Hyundai, Kia and Genesis Gen5W firmware.
- [**subaru-starlink-research**](https://github.com/sgayou/subaru-starlink-research): persistent root code execution on Subaru's StarLink head unit.

## Wireless CarPlay and Android Auto dongles

Many of these units have wired CarPlay, which is what Carlinkit-style dongles plug into. The 2018 Camry and Sienna units got it in the Phase 3 update (see [updates](updates.md#warnings-in-the-bulletins)), and later bulletins list CarPlay fixes for 2018–2021 units. [ludwig-v's reverse-engineering repo](https://github.com/ludwig-v/wireless-carplay-dongle-reverse-engineering) covers them:

- The Carlinkit **4.0** runs software called **U2AW**. It needs a car with factory wired CarPlay, and gives wireless CarPlay plus wireless Android Auto.
- Inside is a Freescale i.MX6 UltraLite.
- With its custom firmware you can install Dropbear (SSH) and get root on the dongle.

That's the dongle, not the head unit, but it's the part of this setup that's already open.
