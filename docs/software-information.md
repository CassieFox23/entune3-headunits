# What the Software Information screen lists

This is a partial reading of the Software Information screen on one 2020 Corolla's Entune 3.0 Audio unit (`17TDT0NA-EA12`, software 1010), from 24 Nov 2026.

The screen is one long scroll. It was read by OCR from a two-minute video of it, first at four frames a second, then at twenty, then every frame around the gaps. The scroll moves too fast in places, so entries are missing, a few names didn't read, and anything unsure is marked. Nothing here was typed off the unit by hand, and the video isn't in this repo.

## How the screen is laid out

1. **A heading in three languages**, English, Spanish and French. The English and Spanish say the licences for the open source software used in the product are shown below. The Spanish goes on to say the original English texts are included; the matching English line didn't read past "For accuracy purposes".
2. **A list of parts**, headed "GNU General Public License and GNU Lesser General Public License" and "for use under the terms of GNU General Public License v2, GNU Lesser General Public License v2.1". Each entry is a name, sometimes a version, its copyright lines, and "Licensed under" a licence.
3. **Where to get the source.** "You can get corresponding open source code and software license information from the following URL. http://www.oss-pioneer.com/car2/nt/0003/". Then two pointers to gnu.org, for the GPL version 2 and for what the screen calls the "GNU Library General Public License Version 2.1". What's at that address is in [software](software.md#pioneers-source-release).
4. **Licence text**, starting with the GNU General Public License, version 2. The video ends in its opening lines.

## The parts it names

In the order they scroll past. "Not read" means the OCR didn't get it, not that the screen leaves it out. Where a part has a clear upstream home, its name links to it (first time it appears); vendor-internal, proprietary and unreadable parts aren't linked.

| Part, as shown | Version shown | Licence shown | Copyright line, in part |
|---|---|---|---|
| [Avahi](https://www.avahi.org) | 0.6 | LGPL v2.1 (unsure, few clean frames) | the Avahi developers |
| [libwebsockets](https://libwebsockets.org) | | LGPL v2.1 (unsure) | Andy Green |
| [libusb](https://libusb.info) | | LGPL v2.1 | Johannes Erdfelt |
| [libmtp](https://libmtp.sourceforge.net) | 1.1.8 | LGPL v2.1 (unsure, one frame) | Linus Walleij |
| [libfuse](https://github.com/libfuse/libfuse) | 2.9.3 | LGPL v2.1 | Miklos Szeredi |
| simple-mtpfs | | not read | |
| [U-Boot](https://www.u-boot.org) | 2013.01 | GPLv2 | Wolfgang Denk, DENX Software Engineering |
| dhd | | GPLv2 | Broadcom Corporation |
| [linux kernel](https://www.kernel.org) | 3.10 | GPLv2 (unsure, one frame) | Linus, the rest not read |
| fdpm | | GPLv2 | Renesas Electronics Corporation |
| s3ctl | | GPLv2 | Renesas Electronics Corporation |
| mmngr | | GPLv2 | Renesas Electronics Corporation |
| uvcs | | GPLv2 | Renesas Electronics Corporation |
| vspm | | GPLv2 | Renesas |
| sliptty | | GPLv2 | PIONEER CORPORATION, 2015 |
| SGX Embedded Systems DDK | | GPLv2 | Imagination Technologies Ltd. |
| [alsa-lib](https://www.alsa-project.org) | 1.0.27.2 | LGPL v2.1 | Abramo Bagnara |
| libmemcpy | | LGPL v2.1 | Free Software Foundation |
| [util-linux](https://github.com/util-linux/util-linux) | | LGPL v2.1 | Theodore Ts'o |
| [faad2](https://github.com/knik0/faad2) | | GPLv2 | M. Bakker, Nero AG |
| [libdaemon](http://0pointer.de/lennart/projects/libdaemon/) | | LGPL v2.1 | |
| mwatp | | LGPL v2.1 | Discretix Technologies Ltd. |
| libusb-compat | | LGPL v2.1 | Johannes Erdfelt |
| eglibc | | LGPL v2.1 | Free Software Foundation |
| libcap | | GPLv2 | Andrew G Morgan |
| [ladspa.h](https://www.ladspa.org) | 1.1 (unsure) | LGPL v2.1 | Richard W.E. Furse and others |
| [glib](https://www.gtk.org) | 2.38.2 | LGPL v2.0 | a long list of names |
| libusb | 1.0.9 | LGPL v2.1 or later | Daniel Drake and others |
| udev | 1.8.2 as read (unsure) | GPLv2 | Kay Sievers |
| media-ctl | | GPLv2 or later | Ideas on board SPRL |
| [iptables](https://www.netfilter.org) | 1.4.21 | not read | the netfilter coreteam |
| [iproute2](https://wiki.linuxfoundation.org/networking/iproute2) | 3.17.0 | GPLv2 | |
| [TagLib](https://taglib.org) | 1.9.1 | LGPL v2.0 | Scott Wheeler |
| [libsndfile](https://libsndfile.github.io/libsndfile/) | 1.0.25 | LGPL v2.1 | Erik de Castro Lopo |
| [gstreamer](https://gstreamer.freedesktop.org) | 1.2.3, marked "Vendor (Renesas)" | LGPL v2.0 | Wim Taymans and others |
| [pulseaudio](https://www.freedesktop.org/wiki/Software/PulseAudio/) | 5.0 | LGPL v2.1 | a long list of names |
| Avahi | 0.6.31-r11.1 (unsure of the ending) | LGPL v2.1 | |
| libdaemon | 0.14 | LGPL v2.1 | Lennart Poettering |
| xdg_mime | chrome-38 | LGPL v2.0 | Lawrence E. Rosen |
| [ffmpeg](https://ffmpeg.org) | chrome-38 | LGPL v2.1 | The Chromium Authors |
| npapi | chrome-38 | LGPL v2.1 | |
| libusb | 1.0 | LGPL v2.1 | Daniel Drake and others |
| [qt](https://www.qt.io) | 5.4.2 | LGPL v2.1 | Digia Plc |
| [libdatrie](https://github.com/tlwg/libdatrie) | 0.2.8 | LGPL v2.1 | Theppitak Karoonboonyanan |
| [libthai](https://linux.thai.net/projects/libthai/) | 0.1.21 | LGPL v2.1 | |
| [libnl](https://www.infradead.org/~tgr/libnl/) (read as `libni`) | 3.2.21 | LGPL v2.1 | Thomas Graf |
| [qrencode](https://github.com/fukuchi/libqrencode) | 3.4.4 | LGPL v2.1 or later | Kentaro Fukuchi |
| [soxr](https://sourceforge.net/projects/soxr/) | 0.1.2 | LGPL, version not read | |
| [libsoup](https://wiki.gnome.org/Projects/libsoup) | 2.45.3 | LGPL, version not read | Collabora Ltd. and others |
| a Thai font file, `THSarabun Bold_20160719_1505.ttf` | | GPLv2, if the line after it belongs to this entry | Thai government bodies, then PIONEER CORPORATION, 2016 |
| xtensa proxy-driver | | GPLv2 (unsure, first letter cut in every frame) | Tensilica |

Left out because its name never showed in a readable frame: the entry just before SGX Embedded Systems DDK, which ends "CORPORATION. Licensed under GPLv2."

Eight rows were also checked by eye on frames of the video: U-Boot, dhd, linux kernel, SGX Embedded Systems DDK, alsa-lib, TagLib, libusb 1.0 and qt.

## What it tells us

- **It's the platform in Pioneer's source release.** The screen lists U-Boot 2013.01 and linux kernel 3.10. The platform source has U-Boot v2013.01 and Linux 3.10.31 ([software](software.md#pioneers-source-release)).
- **The source page fits this unit.** Nine versions here match the build notes in Pioneer's ReadMe archive: iptables 1.4.21, iproute2 3.17.0, TagLib 1.9.1, libdatrie 0.2.8, qrencode 3.4.4, soxr 0.1.2, libsoup 2.45.3, Qt 5.4.2 and libnl 3.2.21. One differs: the screen shows libthai 0.1.21, and the ReadMe names a 0.1.20 download.
- **Renesas.** `fdpm`, `s3ctl`, `mmngr` and `vspm` are Renesas's, and all four have kernel module recipes in the platform source ([software](software.md#pioneers-source-release)).
- **Graphics.** "SGX Embedded Systems DDK" is Imagination Technologies' driver kit, so the graphics core is one of theirs.
- **Wireless.** `dhd` is a Broadcom driver, which points to a Broadcom wireless chip. Keen Lab found a Broadcom BCM4339 in a Lexus unit ([software](software.md#inside-a-related-unit)).
- **A browser engine.** Three parts are tagged `chrome-38`, and Pioneer's ReadMes build a "WebService" from Blink's content shell.

## Filling in the gaps

The second pass, at twenty frames a second, added four rows and filled in three licences. The third read every frame in the 46 seconds around the gaps: it added two rows and settled or half-settled ten licences. Still missing from the screen: the licences for simple-mtpfs and iptables, the licence versions for soxr and libsoup (Pioneer's source release answers those four, below), one part's name, the English heading, and everything past the GPL's opening lines, which the video never reaches. A slower video would get it: each screenful held still for about a second before the next swipe.

Pioneer's source release has the files for those four parts. It's the platform source of September 2017 and the apps archives of 2018 and 2019, and the Corolla's build may differ from it. What the files say:

| Part | Version in the source release | What its files say |
|---|---|---|
| simple-mtpfs | a snapshot named `master`; its `configure.ac` says 0.2 | the Yocto recipe says `LICENSE = "GPLv2"`, and `COPYING` is the GNU General Public License, version 2 |
| iptables | 1.4.21 | `COPYING` is the GNU General Public License, version 2, and the header of `iptables.c` says "either version 2 of the License, or (at your option) any later version" |
| soxr | 0.1.2 | the file headers say "Licence for this file: LGPL v2.1" and point to a `LICENCE` file, which a search of the archive didn't find |
| libsoup | 2.45.3 | `COPYING` is the GNU Library General Public License, version 2, and the README says "libsoup is licensed under the LGPL" |

Those come from the release's files, not from the screen, so the screen's own wording on these four rows is still unread.

## How each part is known

The grades are the four that [sources](sources.md) defines. A part that mixes two has a row for each.

| Part of this page | Grade | Rests on |
|---|---|---|
| The screen's layout and the table of parts | Seen on a real unit | OCR of a two-minute video of one 2020 Corolla's Audio unit, 24 Nov 2026; this page doesn't say whose car, and the table is partial, with unsure entries marked |
| The eight rows checked by eye | Seen on a real unit | frames of the same video |
| That the screen is the platform in Pioneer's source release | Worked out | the screen's U-Boot and kernel versions against the release's |
| That the source page fits this unit (nine matching versions, one mismatch) | Worked out | the screen's versions against Pioneer's ReadMe archive |
| What `fdpm`, `s3ctl`, `mmngr` and `vspm`, SGX and `dhd` point to | Worked out | the names on the screen and the release's recipes; the page's own inference |
| The browser engine from the `chrome-38` tags | Worked out | the tags on the screen and Pioneer's ReadMes |
| The four licences filled in from Pioneer's release | Read in a document | the release's files; the screen's own wording on those rows wasn't read, and the Corolla's build may differ |
