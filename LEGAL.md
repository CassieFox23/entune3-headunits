# Legal

Who owns what here: the licences on this repo's own files, the open source software the notes talk about, and the trademarks they name. It isn't legal advice; [DISCLAIMER.md](DISCLAIMER.md) and [rights](docs/rights.md) say more. Licences were read on 25 Nov 2026.

## This repository

| What | Licence | Whose | Notes |
|---|---|---|---|
| The notes, the content of the [diagrams](docs/diagrams.md), the [Discussions forms](.github/DISCUSSION_TEMPLATE/) and the other Markdown files | [GPL-3.0](LICENSE) | Cassie_Fox | The write-up's own licence |
| [`CITATION.cff`](CITATION.cff), the [README's wordmark](docs/wordmark.png) and the [social preview card](docs/social-preview.png) | [GPL-3.0](LICENSE) | Cassie_Fox | The lettering on both pictures is the ANSI Regular font from [xero/figlet-fonts](https://github.com/xero/figlet-fonts), drawn by the owner's wordmark tool. The font file names no author and no licence. GitHub finds no licence for the collection, and its README names none (all read 1 Dec 2026) |
| The [entropy map](docs/entropy-map.png) | [GPL-3.0](LICENSE) | Cassie_Fox | Drawn with matplotlib from REA 7.0.0's measurements. Its lettering is [Fira Sans](https://github.com/mozilla/Fira) and [FiraCode](https://github.com/tonsky/FiraCode) (as Nerd Fonts' FiraCode Nerd Font Mono), both under the [SIL Open Font License 1.1](https://openfontlicense.org) |
| [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | the [Contributor Covenant](https://www.contributor-covenant.org/version/2/1/code_of_conduct/), version 2.1 | Its attribution is at the end of the file |
| The viewer code inside [`docs/diagrams/*.html`](docs/diagrams/) | [MIT](https://github.com/tt-a1i/archify/blob/v3.2.0/LICENSE) | [archify](https://github.com/tt-a1i/archify) 3.2.0, by tt-a1i and Cocoon AI | Its notice is [below](#archify). archify moved to [Apache-2.0](https://github.com/tt-a1i/archify/blob/main/LICENSE) on 25 Oct 2026, after version 3.2.0 came out |
| The [JetBrains Mono](https://github.com/JetBrains/JetBrainsMono) font inside the same files | [SIL Open Font License 1.1](https://github.com/JetBrains/JetBrainsMono/blob/master/OFL.txt) | The JetBrains Mono Project Authors | The licence text is embedded in each file |

No firmware, update files or Toyota code are in this repo. Quotes from bulletins, manuals and datasheets are short and each links to its source ([sources](docs/sources.md)).

### archify

The diagrams were made with [archify](https://github.com/tt-a1i/archify) 3.2.0, and each `.html` file carries its viewer. archify 3.2.0's licence:

```text
MIT License

Copyright (c) 2026 tt-a1i (Archify)
Copyright (c) 2025 Cocoon AI

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## The head unit's open source parts

The unit's own [Software Information screen](docs/software-information.md) lists 51 entries; some parts show up more than once. By the licence the screen shows for each, as read from a video of it:

| Licence shown | Entries |
|---|---|
| [LGPL v2.1](https://www.gnu.org/licenses/old-licenses/lgpl-2.1.txt) | 26, two of them "or later" |
| [GPL v2](https://www.gnu.org/licenses/old-licenses/gpl-2.0.txt) | 17, one of them "or later" |
| [LGPL v2.0](https://www.gnu.org/licenses/old-licenses/lgpl-2.0.html) | 4 |
| LGPL, version not read | 2 |
| Not read | 2 |

Some of those readings are marked unsure. The full list, with versions and copyright lines, is in [software-information](docs/software-information.md). Pioneer publishes the source for them at [oss-pioneer.com/car2/nt/0003](https://www.oss-pioneer.com/car2/nt/0003/) ([software](docs/software.md#pioneers-source-release)). None of it is in this repo. What those licences let you do is in [rights](docs/rights.md#the-open-source-licences).

## Projects and tools the notes link to

Each project's licence as GitHub reports it, or as its own licence file says where GitHub can't name one. "No licence file" means none was found, so the usual rule applies: all rights are kept by the author, and the notes only link to it.

| Project | What the notes use it for | Licence |
|---|---|---|
| [DiPlay-Pioneer](https://github.com/gggggggg9910/DiPlay-Pioneer) | Notes on an Android-based Camry unit ([software](docs/software.md#an-android-exception)) | [GPL-3.0](https://github.com/gggggggg9910/DiPlay-Pioneer/blob/main/LICENSE) |
| [DiPlay](https://github.com/shihabal3amri/DiPlay) | The CarPlay receiver DiPlay-Pioneer adapts ([related](docs/related.md#toyota-head-units)) | [GPL-3.0](https://github.com/shihabal3amri/DiPlay/blob/main/LICENSE) |
| [pioneer-firmware](https://github.com/LennartF22/pioneer-firmware) | The aftermarket Pioneer update format ([related](docs/related.md#pioneer-aftermarket-head-units)) | [GPL-3.0](https://github.com/LennartF22/pioneer-firmware/blob/main/LICENSE) |
| [wireless-carplay-dongle-reverse-engineering](https://github.com/ludwig-v/wireless-carplay-dongle-reverse-engineering) | Wireless CarPlay dongles ([related](docs/related.md#wireless-carplay-and-android-auto-dongles)) | [GPL-3.0](https://github.com/ludwig-v/wireless-carplay-dongle-reverse-engineering/blob/master/LICENSE) |
| [unblob](https://github.com/onekey-sec/unblob) | A tool run on the navigation update's data ([updates](docs/updates.md)) | [MIT](https://github.com/onekey-sec/unblob/blob/main/LICENSE) |
| [subaru-starlink-research](https://github.com/sgayou/subaru-starlink-research) | Another brand's head unit ([related](docs/related.md#other-brands-for-how-its-done)) | [MIT](https://github.com/sgayou/subaru-starlink-research/blob/master/LICENSE) |
| [optskug/docs](https://github.com/optskug/docs) | The openpilot community's work on Toyota's SecOC message authentication for driver-assist ECUs ([related](docs/related.md#other-toyota-firmware-reverse-engineered)) | [CC BY 4.0](https://github.com/optskug/docs/blob/main/LICENSE) |
| [HKG_Gen5W_ReverseEngineer](https://github.com/cantcs/HKG_Gen5W_ReverseEngineer) | Another brand's head unit ([related](docs/related.md#other-brands-for-how-its-done)) | No licence file |
| [CD-I_ADPCM_audio_codec_KIWI_122](https://github.com/profi-max/CD-I_ADPCM_audio_codec_KIWI_122) | Sound from a Toyota navigation voice file ([updates](docs/updates.md)) | No licence file |
| [Linux](https://github.com/torvalds/linux) | Renesas pin-control files and the E2 boards' device trees ([chips](docs/chips.md#renesass-own-e2-boards)) | GPL-2.0 with the Linux syscall note (its [`COPYING`](https://github.com/torvalds/linux/blob/master/COPYING) file) |
| [U-Boot](https://github.com/u-boot/u-boot) | The E2 boards' bootloader files ([chips](docs/chips.md#renesass-own-e2-boards)) | GPL-2.0, much of it also "any later version" (its [`Licenses/README`](https://github.com/u-boot/u-boot/blob/master/Licenses/README)) |
| [archify](https://github.com/tt-a1i/archify) | Making the diagrams ([diagrams](docs/diagrams.md#how-they-were-made)) | [Apache-2.0](https://github.com/tt-a1i/archify/blob/main/LICENSE) today; [MIT](https://github.com/tt-a1i/archify/blob/v3.2.0/LICENSE) for version 3.2.0, which was used here |

## Trademarks

- Toyota and Lexus are trademarks of Toyota Motor Corporation. Entune is the name Toyota gave these systems. Toyota's US registration of the word, applied for in 2010, was cancelled on 12 August 2022, because no acceptable declaration to keep it alive was filed. A TMview search lists one live Toyota registration of it, in Australia to Toyota Motor Corporation Australia Limited, and an expired one in New Zealand. Other owners hold registrations of the word elsewhere, the EU among them.
- Pioneer is a trademark of Pioneer Corporation.
- Panasonic is a trademark of Panasonic Holdings Corporation.
- DENSO is a trademark of DENSO Corporation.
- Renesas and R-Car are trademarks of Renesas Electronics Corporation. A TMview search lists R-Car as registered to it at the EU office and in the UK, India and China; its US registration was cancelled on 17 October 2025. RZ/G is its product name, and no register was searched for that one.
- NXP is a trademark of NXP B.V. i.MX is its product name. The one US application for I.MX read here was abandoned on 3 September 2024, and NXP's own list of its marks, which it calls "not comprehensive", doesn't name it. No register was searched by name.
- Arm and Cortex are trademarks of Arm Limited.
- Apple CarPlay is a trademark of Apple Inc.
- Android is a trademark of Google LLC. Android Auto is on Google's own list of its trademarks, which it calls "illustrative, non-exhaustive".
- Amazon and Alexa are trademarks of Amazon.com, Inc. or its affiliates. The US register lists both under Amazon Technologies, Inc.
- Linux is the registered trademark of Linus Torvalds in the U.S. and other countries, in the wording the Linux Foundation asks for.
- Yocto Project is a trademark of The Linux Foundation. Automotive Grade Linux is on the Foundation's own list of its registered trademarks.
- The Bluetooth word mark is owned by the Bluetooth SIG, Inc.
- Wi-Fi is a trademark of the Wi-Fi Alliance.
- QNX is a trademark of BlackBerry Limited.
- Qt is a trademark of The Qt Company Ltd.
- Suzuki is a trademark of Suzuki Motor Corporation.
- Clarion is a trademark of Faurecia Clarion Electronics Co., Ltd.
- Faurecia is a trademark of FORVIA.
- Telechips is a trademark of Telechips Inc.
- Kirloskar is a mark of Kirloskar Proprietary Limited, by that company's own website. Toyota Kirloskar Motor is a trademark of Toyota Kirloskar Motor Private Limited, registered in India, as a TMview search lists it.
- Toyota Tsusho Corporation is a company name, and a red shield design is registered to it in the US. Marks with the words "Toyota Tsusho" in them have more than one owner. A TMview search on 25 Nov 2026 listed "TOYOTA TSUSHO" alone as registered in the Czech Republic to Toyota Tsusho Praha s.r.o., and "TOYOTA TSUSHO NEXTY ELECTRONICS" as registered to Toyota Jidosha Kabushiki Kaisha, which is Toyota Motor Corporation, in the US and six other places, and to Toyota Tsusho Corporation in India.

How these were checked, on 25 Nov 2026: where a line names an owner and says nothing more, that is how the US trademark register listed the mark's owner, from one record per mark, found by a web search and then read on the register. The register wasn't searched by name. It prints Toyota Motor Corporation as Toyota Jidosha Kabushiki Kaisha, and a TMview listing gives both names together. Lines that rest on something else say so: an owner's own list or website, or a TMview search, which lists many offices' records, India's and Japan's among them. The last six lines cover names in the note on Toyota's Global Infotainment System Portal ([related](docs/related.md#toyota-head-units)). The register records and the TMview searches are in [sources](docs/sources.md#trademark-records), the owners' lists and Kirloskar's page under [other pages](docs/sources.md#other-pages), and the two company pages under [Toyota pages](docs/sources.md#toyota-pages).

Other names in these notes, of carmakers, chip and part makers, websites and projects, belong to their owners. They're used only to say what's being talked about. None of these companies made, checked or endorses this repo.
