# What runs inside

## Automotive Grade Linux

Toyota picked [Automotive Grade Linux](https://www.automotivelinux.org/) (AGL) for this generation. AGL is an open source project hosted by the Linux Foundation: a Linux-based operating system and app framework that carmakers and suppliers build on together.

From the Linux Foundation's [announcement](https://www.linuxfoundation.org/press/press-release/automotive-grade-linux-platform-debuts-on-the-2018-toyota-camry) of 31 May 2017:

- Toyota adopted the AGL platform for its next-generation infotainment system.
- The 2018 Camry would be the first Toyota on the US market with the AGL-based system, and it would "roll out to most Toyota and Lexus vehicles in North America".
- Toyota "actively contributes code back to the AGL platform and will be sharing additional code as their next-generation infotainment system is rolled out."

[Wikipedia's Entune page](https://en.wikipedia.org/wiki/Toyota_Entune) says Entune 3.0 is based on AGL, and that earlier Entune versions ran BlackBerry's QNX.

AGL's own code is public and free to download. It's the shared base, though, not Toyota's build of it.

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

## Open source notices

Linux and many of the parts around it are GPL-licensed, so a car that ships them owes buyers the source for those parts. Toyota's [vehicle software licence](https://www.toyota.com/content/dam/toyota/privacyvts/pdf/vehicle-software-end-user-license-agreement.pdf), section 5, says the vehicle "may contain free/open source software", and that more information on it "is provided via the Additional Terms – typically, in your Vehicle's Owner's Manual(s)".

No public download of Toyota's source for these head units turned up in a search on 24 Nov 2026. That doesn't mean there isn't one. The next places to look are the multimedia owner's manual and the head unit's own settings screens for a licence or open source notice.
