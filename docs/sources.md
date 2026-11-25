# Sources

This is the reference list the other pages cite, in APA 7 style. It is grouped by kind of source: [bulletins](#bulletins), [Toyota pages](#toyota-pages), [other pages](#other-pages), [chip manuals](#chip-manuals), [FCC filings](#fcc-filings), [trademark records](#trademark-records), [parts for sale](#parts-for-sale) and [one real unit](#a-real-unit).

Conventions:

- **Read line.** Under each reference, the first line gives the time it was read, in UTC (`Read 2026-11-25 03:32 UTC`). The times are taken from the research sessions' own logs. All reads to date fall on 25 November 2026 (UTC). Software that was run has a `Run` line in its place, and the first-hand material under [A real unit](#a-real-unit) has none. The [trademark records](#trademark-records) keep their read times in a table.
- **What counts as a read.** The page or file itself came back whole, by one of these routes: a command naming its address, a loop that built its address, GitHub's API, a fetch agent, or another address for the same document (an old link that redirects, or the PDF behind an FCC exhibit page). Some reads were made by the repo's owner in a browser: of pages that load only by script (two Toyota pages, one of them on HackerOne, and the TMview searches), and of one page that refuses automated fetches. A status check that discarded the page, a search result and a failed fetch do not count. More than half of the times come from a loop or another address, not from a command naming the exact address.
- **Dates.** A date printed on a document is written like 20 July 2018. Where APA asks for a retrieval date, for a page that carries no date of its own, it is the UTC date of the read.

## Bulletins

The bulletins are public on NHTSA's site, and each names its market as USA. They were found with web searches for the bulletin titles, like "Entune Audio Head Unit Software Update", on `static.nhtsa.gov`, and at 2026-11-25 06:40 UTC the list was checked against NHTSA's own files ([the flat-file sweep](#the-flat-file-sweep)). For a bulletin, "read" means the applicability box, the file tables and the parts quoted, not every page.

Model coverage in the Covers lines is from each bulletin's applicability box or, where that wasn't read, its file table. The date in each reference is the one printed at the top of the bulletin. Where a bulletin has a revision notice, its date is in the Covers line.

- Toyota Motor Sales, USA. (2016, May 11). *Entune Audio head unit software update (Panasonic)* (Technical Service Bulletin T-SB-0035-16). https://static.nhtsa.gov/odi/tsbs/2016/MC-10140580-9999.pdf  
  Read 2026-11-25 06:34 UTC. Covers: Panasonic, earlier head units. 2014–2015 4Runner, Highlander, Highlander HV, Sequoia, Tacoma, Tundra; 2015 Avalon, Avalon HV, Prius V, Sienna, Venza. Its files are named `13T…-DA…`.
- Toyota Motor Sales, USA. (2017a, July 7). *Entune Audio head unit software update (Fujitsu Ten)* (Technical Service Bulletin T-SB-0234-17 Rev2). https://static.nhtsa.gov/odi/tsbs/2018/MC-10143941-9999.pdf  
  Read 2026-11-25 06:34 UTC. Covers: Fujitsu Ten, earlier head units. 2016–2017 Camry, Camry HV; 2016–2018 Corolla, Prius C, RAV4, RAV4 HV. Its files are named `15T…-CA…`. Revised 20 July 2018. Read again at 2026-11-25 19:17 UTC for the table's three file names: `15TBDANA-CA01_1134`, `15TDDANA-CA01_2239` and `15TDANNA-CA01_2239`.
- Toyota Motor Sales, USA. (2017b, August 18). *Entune Audio head unit software update (Pioneer)* (Technical Service Bulletin T-SB-0274-17 Rev1). https://static.nhtsa.gov/odi/tsbs/2018/MC-10129201-9999.pdf  
  Read 2026-11-25 03:02 UTC. Covers: Pioneer. 2018 Camry: `17TDT0NA-EA00_1021.kwi`. Revised 4 January 2018.
- Toyota Motor Sales, USA. (2018a, June 22). *Entune Audio head unit software update (Pioneer)* (Technical Service Bulletin T-SB-0052-18). https://static.nhtsa.gov/odi/tsbs/2018/MC-10142907-9999.pdf  
  Read 2026-11-25 03:02 UTC. Covers: Pioneer. 2018 Camry: `17TDT0NA-EA00_1022.kwi`.
- Toyota Motor Sales, USA. (2018b, November 28). *Entune Audio head unit software update (Pioneer)* (Technical Service Bulletin T-SB-0143-18 Rev1). https://static.nhtsa.gov/odi/tsbs/2019/MC-10162252-9999.pdf  
  Read 2026-11-25 01:47 UTC. Covers: Pioneer. Includes 2020 Corolla. Revision notice dated 15 May 2019.
- Toyota Motor Sales, USA. (2018c, November 28). *Entune Audio head unit software update (Pioneer)* (Technical Service Bulletin T-SB-0143-18 Rev2). https://static.nhtsa.gov/odi/tsbs/2019/MC-10162742-9999.pdf  
  Read 2026-11-25 01:47 UTC. Covers: Pioneer. Includes 2020 Corolla. Revision notice dated 7 June 2019.
- Toyota Motor Sales, USA. (2019a, January 7). *Entune 3.0 App Suite Connect* (Technical Service Bulletin T-SB-0008-19). https://static.nhtsa.gov/odi/tsbs/2019/MC-10153269-9999.pdf  
  Read 2026-11-25 01:41 UTC. Covers: no maker named. Entune 3.0 App Suite Connect setup.
- Toyota Motor Sales, USA. (2019b, April 10). *Entune Audio head unit software update (Panasonic)* (Technical Service Bulletin T-SB-0041-19 Rev1). https://static.nhtsa.gov/odi/tsbs/2020/MC-10173742-9999.pdf  
  Read 2026-11-25 01:47 UTC. Covers: Panasonic. Camry, Sienna. Revision notice dated 4 March 2020.
- Toyota Motor Sales, USA. (2019c, April 10). *Entune Audio head unit software update (Panasonic)* (Technical Service Bulletin T-SB-0041-19 Rev2). https://static.nhtsa.gov/odi/tsbs/2020/MC-10173989-9999.pdf  
  Read 2026-11-25 01:47 UTC. Covers: Panasonic. Camry, Sienna. Revision notice dated 27 March 2020.
- Toyota Motor Sales, USA. (2019d, May 6). *Multimedia system enhancements - Phase 3 (Pioneer)* (Technical Service Bulletin T-SB-0055-19 Rev1). https://static.nhtsa.gov/odi/tsbs/2019/MC-10161542-9999.pdf  
  Read 2026-11-25 03:02 UTC. Covers: Pioneer. 2018 Camry, Sienna: the Phase 3 zips, replaced by T-SB-0044-20. Revision notice dated 28 May 2019.
- Toyota Motor Sales, USA. (2019e, October 16). *Entune Audio head unit software update (Denso-Ten)* (Technical Service Bulletin T-SB-0146-19). https://static.nhtsa.gov/odi/tsbs/2019/MC-10168522-9999.pdf  
  Read 2026-11-25 01:47 UTC. Covers: Denso-Ten. Includes Tundra Audio Plus.
- Toyota Motor Sales, USA. (2019f, October 16). *Audio head unit software update (Denso-Ten)* (Technical Service Bulletin T-SB-0146-19 Rev2). https://static.nhtsa.gov/odi/tsbs/2021/MC-10187274-9999.pdf  
  Read 2026-11-25 06:43 UTC. Covers: Denso-Ten. 2020–2021 Highlander, Highlander HV, RAV4, RAV4 HV, Tundra. Revision notice dated 5 January 2021.
- Toyota Motor Sales, USA. (2019g, November 18). *Entune Audio head unit software update (Pioneer)* (Technical Service Bulletin T-SB-0160-19). https://static.nhtsa.gov/odi/tsbs/2019/MC-10169333-9999.pdf  
  Read 2026-11-25 01:47 UTC. Covers: Pioneer. Includes 2020 Corolla and 2019 Corolla Hatchback. Replaced by T-SB-0071-20.
- Toyota Motor Sales, USA. (2019h, November 18). *Entune Audio head unit software update (Pioneer)* (Technical Service Bulletin T-SB-0160-19 Rev1). https://static.nhtsa.gov/odi/tsbs/2020/MC-10171450-9999.pdf  
  Read 2026-11-25 01:47 UTC. Covers: Pioneer. Includes 2020 Corolla and 2019 Corolla Hatchback. Replaced by T-SB-0071-20. Revision notice dated 15 January 2020.
- Toyota Motor Sales, USA. (2019i, November 20). *Audio head unit software update (Panasonic)* (Technical Service Bulletin T-SB-0161-19 Rev1). https://static.nhtsa.gov/odi/tsbs/2020/MC-10171442-9999.pdf  
  Read 2026-11-25 01:47 UTC. Covers: Panasonic. 2020 4Runner, Camry, Camry HV, Sequoia, Tundra. Revision notice dated 13 January 2020.
- Toyota Motor Sales, USA. (2020a, May 1). *Multimedia system enhancements - Phase 3 (Pioneer)* (Technical Service Bulletin T-SB-0044-20). https://static.nhtsa.gov/odi/tsbs/2020/MC-10176281-9999.pdf  
  Read 2026-11-25 01:47 UTC. Covers: Pioneer. 2018 Camry, Sienna: the "Phase 3" reformat.
- Toyota Motor Sales, USA. (2020b, May 11). *Entune Audio head unit software update (Panasonic)* (Technical Service Bulletin T-SB-0046-20). https://static.nhtsa.gov/odi/tsbs/2020/MC-10176349-9999.pdf  
  Read 2026-11-25 01:47 UTC. Covers: Panasonic. 2018–2019 Camry, Sienna.
- Toyota Motor Sales, USA. (2020c, July 23). *Entune Audio head unit software update (Pioneer)* (Technical Service Bulletin T-SB-0071-20 Rev1). https://static.nhtsa.gov/odi/tsbs/2021/MC-10198135-9999.pdf  
  Read 2026-11-25 01:47 UTC. Covers: Pioneer. 2019–2020 Avalon; 2019 C-HR, Corolla Hatchback, RAV4; 2018–2019 Camry; 2020 Corolla, Prius; 2018–2020 Sienna. Revised 19 May 2021.
- Toyota Motor Sales, USA. (2021a, May 3). *Audio head unit software update (Pioneer)* (Technical Service Bulletin T-SB-0025-21). https://static.nhtsa.gov/odi/tsbs/2021/MC-10198104-9999.pdf  
  Read 2026-11-25 01:47 UTC. Covers: Pioneer. 2020–2021 4Runner, C-HR, Camry, Corolla Hatchback, Highlander, RAV4, Tacoma, Tundra; 2021 Avalon, Corolla, Prius, RAV4 Prime.
- Toyota Motor Sales, USA. (2021b, June 9). *Audio head unit software update (Panasonic)* (Technical Service Bulletin T-SB-0043-21 Rev1). https://static.nhtsa.gov/odi/tsbs/2022/MC-10207940-9999.pdf  
  Read 2026-11-25 06:43 UTC. Covers: Panasonic. 2020–2022 4Runner, Camry, Camry HV, Highlander, Highlander HV, Sequoia; 2021–2022 Sienna HV, Venza HV; 2020–2021 Tundra. Replaces T-SB-0066-20. Revision notice dated 7 January 2022.
- Toyota Motor Sales, USA. (2021c, July 9). *Audio head unit software update (Panasonic)* (Technical Service Bulletin T-SB-0053-21). https://static.nhtsa.gov/odi/tsbs/2021/MC-10201368-9999.pdf  
  Read 2026-11-25 01:47 UTC. Covers: Panasonic. Camry, Sienna.

### The flat-file sweep

NHTSA publishes every manufacturer communication it receives as tab-separated files, in five-year pieces. At 2026-11-25 06:40 UTC the 2015–2019 and 2020–2024 pieces were downloaded and read (about 4.5 million lines) and filtered to Toyota entries that mention Entune, a head unit, multimedia, Audio Plus, navigation software, CarPlay or Android Auto. That left 271 communications from 2012 to 2024, and 73 of them are about a software update, Phase 3 or Entune 3.0.

The ones for Entune 3.0-era units that weren't opened, going by the file's own summaries:

- T-SB-0235-17, then T-SB-0068-18 in its place: setting up Entune App Suite Connect on Entune 3.0 units.
- T-SB-0233-17 Rev1: 2018 Camry and Sienna.
- T-SB-0285-17, with two revisions: 2018 Camry Audio Plus and Premium Audio.
- T-SB-0074-18, with one revision: 2018 Sienna Audio Plus.
- T-SB-0039-19, with one revision: 2019 RAV4 and Sienna Audio Plus and Premium Audio.
- T-SB-0053-19 and T-SB-0057-19: the Phase 3 update for Audio Plus and for Premium Audio.
- T-SB-0066-20, with two revisions: 2020–2021 Audio Plus and Premium Audio. T-SB-0043-21 replaced it.
- T-SB-0236-17, then T-SB-0031-20 in its place: Prius Prime Premium Audio, titled "(Denso)".
- Five tech tips: T-TT-0460-17, T-TT-0467-17, T-TT-0470-17, T-TT-0566-19 and T-TT-0618-20.

A bulletin's PDF sits at `https://static.nhtsa.gov/odi/tsbs/<year>/MC-<NHTSA ID>-9999.pdf`.

## Toyota pages

- Clifford, J. (2021, July 7). *Toyota Apple CarPlay and Android Auto upgrade*. Toyota UK Magazine. https://mag.toyota.co.uk/toyota-apple-carplay-and-android-auto-upgrade/  
  Read 2026-11-25 19:05 UTC. Used for: the upgrade that adds Apple CarPlay and Android Auto to the Toyota Touch 2 system of UK cars, its list of cars, and its footnote on the "enhanced multimedia system". The page shows a second date, 29 December 2023, with no label. Two replies signed "Toyota UK" on its comment page 30 (https://mag.toyota.co.uk/toyota-apple-carplay-and-android-auto-upgrade/comment-page-30/, read at the same time) are quoted: one of 21 April 2023 on the retrofit's "extra equipment", and one of 12 May 2023 on Corollas built in 2018. Only Toyota UK's own words are taken from the comments.
- Toyota Australia. (2019, November 1). *Toyota introduces Apple Carplay®/Android Auto™ on select vehicles* [Press release]. https://www.toyota.com.au/news/toyota-introduces-apple-carplay-android-auto-on-select-vehicles  
  Read 2026-11-25 18:57 UTC, by the repo's owner in a browser: the page answers 403 to an automated fetch, so its text was read from the owner's copy, and the time is when that copy was handed over. Used for: the dealer retrofit of Apple CarPlay and Android Auto from 1 November 2019, free for "the all-new HiAce and RAV4" and $199 for the "latest generation Camry, Corolla hatch, and recently upgraded Prius". The page's table of sale dates came through flattened in that copy, so the dates on the related page are GoAuto's ([other pages](#other-pages)).
- Toyota Canada. (n.d.). *Toyota Entune 3.0: Help centre*. Retrieved November 25, 2026, from https://www.toyota.ca/en/discover/connected-services/help-centre/entune/  
  Read 2026-11-25 03:48 UTC, and again at 15:48 UTC. Used for: "App Suite services were discontinued in October 2023"; "Support for Scout GPS Link ended on October 30, 2023"; the 2020 Corolla in both of the page's tables of affected Canadian models.
- Toyota Kirloskar Motor & Toyota Tsusho Corporation. (n.d.-a). *Global Infotainment System Portal* [Home page]. Retrieved November 25, 2026, from https://www.global-infotainment-system-toyota.com/en/top.html  
  Read 2026-11-25 18:27 UTC. Used for: the portal's own words, "all relevant information related to your Display Audio", and its footer, "Copyright ©2022 Toyota Kirloskar Motor" and "Copyright ©2022 Toyota Tsusho Corporation". The entries below take the author from that footer.
- Toyota Kirloskar Motor & Toyota Tsusho Corporation. (n.d.-b). *Infotainment System: Operating instructions* (82t-t-d-7in-en_1.0.pdf) [User manual]. Global Infotainment System Portal. Retrieved November 25, 2026, from https://www.global-infotainment-system-toyota.com/images/82t-t-d-7in-en_1.0.pdf  
  Read 2026-11-25 18:28 UTC. Used for: the "7” WVGA Touch Screen" label (page 8 of the PDF), and section 16, Certification, on printed page 61 (page 63 of the PDF): "Development: Faurecia Clarion Electronics Co., Ltd." and "Model: 77S0/55T0". The file is 68 pages and 99,190,334 bytes, made on 26 September 2024 and changed on 15 May 2025. The portal offers a manual per model code, and the others weren't opened. Its User Manual page picks the file by script, so a link from that page to this file wasn't seen. The author here is the portal's footer name; the manual's own disclaimer names Toyota Motor Corporation. The file isn't in this repo.
- Toyota Kirloskar Motor & Toyota Tsusho Corporation. (n.d.-c). *Open Source Software License* [Web page]. Global Infotainment System Portal. Retrieved November 25, 2026, from https://www.global-infotainment-system-toyota.com/en/oss/index.html  
  Read 2026-11-25 18:27 UTC. Used for: its three downloads and the model codes it gives for each: `OSS_License.zip`; `OSS_M10_R4.2.zip` for 82T0, 82T1, 82T2, 82TA, 82TB, 82TK and 82TL; `OSS_YFG_R2.0.zip` for 76T8, 76TQ and 76TR.
- Toyota Kirloskar Motor & Toyota Tsusho Corporation. (n.d.-d). *OSS_License.zip* [Licence texts]. Global Infotainment System Portal. Retrieved November 25, 2026, from https://www.global-infotainment-system-toyota.com/images/OSS_License.zip  
  Read 2026-11-25 18:28 UTC. SHA-256 `73ca4054fb87664d48f827b3c89b1727315ff3cc2e9a4056b19004efac2cdddd`. Used for: 1,199,947 bytes; 217 folders, each with one licence text; the files' own dates run from 26 April 2021 to 17 March 2022; the package names include `linux-telechips`, `weston` and `systemd`, and the Telechips text is headed "Telechips ALS 2.6.1 (SDK: TCC897x_Linux_IVI_1.8.1)". Read without being run, in a scratch folder outside the repo. The file isn't in this repo.
- Toyota Kirloskar Motor & Toyota Tsusho Corporation. (n.d.-e). *OSS_M10_R4.2.zip* [Source code archive]. Global Infotainment System Portal. Retrieved November 25, 2026, from https://www.global-infotainment-system-toyota.com/images/OSS_M10_R4.2.zip  
  Read 2026-11-25 18:28 UTC. SHA-256 `8739c76e681f900923b900c9df0ef75cf421d39cabb54650c4b9ad19b6a76d85`. Used for: it is 22 bytes, a zip with no entries. The file isn't in this repo.
- Toyota Kirloskar Motor & Toyota Tsusho Corporation. (n.d.-f). *OSS_YFG_R2.0.zip* [Source code archive]. Global Infotainment System Portal. Retrieved November 25, 2026, from https://www.global-infotainment-system-toyota.com/images/OSS_YFG_R2.0.zip  
  Read 2026-11-25 18:29 UTC. SHA-256 `595ebef6764eec8255e97a948b9af0836b9070cb0cd90dc104e2b733b9c4f57e`. Used for: 378,716,706 bytes; 105 source tarballs and an `index.html` that says "The following Open Source Software components are contained in 2022 global Suzuki models." The kernel tarball is Linux 3.18.24 by its top Makefile, with device trees and defconfigs named for several makers, among them `tcc8971-linux-clarion.dts`, `tcc8971-linux-suzuki.dts` and `tcc_als_toyota_defconfig`. Read without being built or run, in a scratch folder outside the repo. The file isn't in this repo.
- Toyota Kirloskar Motor & Toyota Tsusho Corporation. (n.d.-g). *Software Update* [Web page]. Global Infotainment System Portal. Retrieved November 25, 2026, from https://www.global-infotainment-system-toyota.com/en/software-update/index.html  
  Read 2026-11-25 18:27 UTC. Used for: the model code, which it says is the first four alphanumeric characters of "System Version" (`aaaa.bb.cc`), found under Settings, then "System Info and Software Update"; its dropdown lists 24 model codes.
- Toyota Kirloskar Motor Private Limited. (2022, March 8). *Privacy policy* [Toyota i-Connect]. https://www.toyotabharat.com/toyota-i-connect/privacy-policy.html  
  Read 2026-11-25 19:44 UTC. Used for: the company's name as it prints it, "TOYOTA KIRLOSKAR MOTOR PRIVATE LIMITED". The page is about one app and says nothing about trademarks in the company's name.
- Toyota Motor North America. (2018, November 15). *All-new 2020 Toyota Corolla ready to rock the sedan world* [Press release]. Toyota USA Newsroom. https://pressroom.toyota.com/all-new-2020-toyota-corolla-ready-to-rock-the-sedan-world/  
  Read 2026-11-25 16:22 UTC. Used for: which 2020 Corolla sedan trim got which Entune 3.0 tier, and the L's 7-inch screen.
- Toyota Motor North America. (2020, July 15). *2021 Toyota Corolla Apex Edition aims for the curves in bold style* [Press release]. Toyota USA Newsroom. https://pressroom.toyota.com/2021-toyota-corolla-apex-edition-aims-for-the-curves-in-bold-style/  
  Read 2026-11-25 06:38 UTC. Used for: Android Auto arriving with the 2021 Corolla.
- Toyota Motor North America. (2021, June 11). *Toyota Motor North America introduces next-generation multimedia system to deliver best in-car user experience* [Press release]. Toyota USA Newsroom. https://pressroom.toyota.com/toyota-motor-north-america-introduces-next-generation-multimedia-system-to-deliver-best-in-car-user-experience/  
  Read 2026-11-25 03:49 UTC, and again at 15:49 UTC. Used for: it debuts in the fourth quarter of 2021, and it doesn't name Entune.
- Toyota Motor North America. (2024, June 27). *Toyota* [Vulnerability disclosure program page]. HackerOne. Retrieved November 25, 2026, from https://hackerone.com/toyota  
  Read 2026-11-25 21:53 UTC, by the repo's owner in a browser: the page loads only by script (a fetch at 21:38 UTC brought back a 3,627-byte shell), so its text was read from the owner's copy, and the time is when that copy was handed over. Used for: vehicles being in scope ("Toyota or Lexus vehicles"); the Submit Report button; what "Toyota" means on the page (Toyota Motor North America, Inc.) and the passing of other reports to the Toyota company concerned; the proof of concept a vehicle report needs; the vehicle exclusions ("physical destruction or unauthorized modifications", "non-current vehicle software"); and the agreement not to disclose a report. The page says it was last updated on 27 June 2024, and its counter showed 87 reports received in 90 days. Only the program guidelines text was handed over. The page's Scope tab, which it says lists more properties in scope (its counter showed 28 assets), wasn't read.
- Toyota Motor Sales, Inc. (n.d.). *TIS*. Retrieved November 25, 2026, from https://techinfo.toyota.com  
  Read 2026-11-25 04:03 UTC; only its login page was reached. Used for: Toyota's service site, TIS, which the bulletins name for the USB drive requirements.
- Toyota Motor Sales, U.S.A., Inc. (n.d.-a). *Corolla owner's manual* (Publication No. OM12K77U). Retrieved November 25, 2026, from https://s3.amazonaws.com/toyota.site.p01/toyota/manuals/OM12K77U/OM12K77U.pdf  
  Read 2026-11-25 03:42 UTC. Used for: printed page 332, page 334 of the PDF: the FCC IDs in the Entune audio chapter's Certification box. The PDF was made on 26 March 2019. Who runs that download address wasn't checked.
- Toyota Motor Sales, U.S.A., Inc. (n.d.-b). *Multimedia owner's manual* (Publication No. OM52L19U). Retrieved November 25, 2026, from https://assets.sia.toyota.com/publications/en/omnav-s/OM52L19U/pdf/OM52L19U.pdf  
  Read 2026-11-25 02:47 UTC. Used for: page 42 of the PDF: the General settings, including the software information item. The PDF was made in 2018.
- Toyota Motor Sales, U.S.A., Inc. (n.d.-c). *Toyota audio multimedia system updates*. Toyota Software. Retrieved November 25, 2026, from https://www.toyota.com/firmware-updates  
  Read 2026-11-25 01:39 UTC. Used for: the owner portal.
- Toyota Motor Sales, U.S.A., Inc. (n.d.-d). *Toyota multimedia system updates: How to download the software update from your computer*. Retrieved November 25, 2026, from https://www.toyota.com/content/dam/sdp/toyota/assets/ToyotaSDPUserGuide.pdf  
  Read 2026-11-25 01:39 UTC. Used for: the owner portal's download guide.
- Toyota Motor Sales, U.S.A., Inc. (n.d.-e). *Toyota vehicle software end user license agreement*. Retrieved November 25, 2026, from https://www.toyota.com/content/dam/toyota/privacyvts/pdf/vehicle-software-end-user-license-agreement.pdf  
  Read 2026-11-25 01:42 UTC. Used for: section 5 on open source software, and, read again at 2026-11-25 06:17 UTC, sections 3, 7 and 9. The PDF was made on 10 August 2021.
- Toyota Motor Sales, U.S.A., Inc. (n.d.-f). *Highlander, Highlander HV: Navigation system owner's manual* (Publication No. OM0E140U). Retrieved November 25, 2026, from https://assets.sia.toyota.com/publications/en/omnav-s/OM0E140U/pdf/OM0E140U.pdf  
  Read 2026-11-25 18:56 UTC. SHA-256 `17ee0ca8944d8f7a587a914a53867bfa8bddcf9ea3b9d45cb07f13d3ff95c99e`. Used for: page 14 of the PDF, the "Software license for the 12.3-inch display" box and the DENSO address in it; pages 31 and 32, the "Toyota multi-operation touch" section ("12.3-inch display model only") and a QNX copyright line on its settings screen; page 374, the Connected Services overview's "Free/Open Source Software Information" note and its DENSO address. The PDF has 412 pages and was made on 16 July 2021. It has no title field, so the title here is read from its page footers.
- Toyota Motor Sales, U.S.A., Inc. (n.d.-g). *Navigation system owner's manual* (Publication No. OM62086U). Retrieved November 25, 2026, from https://assets.sia.toyota.com/publications/en/omnav-s/OM62086U/pdf/OM62086U.pdf  
  Read 2026-11-25 18:56 UTC. SHA-256 `0e17188a73f76089d1804e67f5c0df40832015d909ae4cab61b8d8d31aa06d48`. Used for: page 14 of the PDF, the same 12.3-inch display box and address; page 270, a Denso-Ten address in the "Software license" note on the Panoramic view monitor page; page 309, the Connected Services overview's DENSO address. Its box on page 14 prints "12.3 inch", with no hyphen. The PDF has 344 pages and was made on 21 June 2021. It has no title field and its text names no model, so the title here is a description.
- Toyota Motor Sales, U.S.A., Inc. (2019, December 12). *Connected services | 2020 vehicles*. https://www.toyota.com/content/dam/toyota/audio-multimedia/pdf/new/MY20_Connected_Services_Table.pdf  
  Read 2026-11-25 01:54 UTC. Used for: which tiers each model came with.
- Toyota Motor Sales, U.S.A., Inc. (2020, October). *Connected services | 2021 vehicles*. https://www.toyota.com/content/dam/toyota/audio-multimedia/pdf/new/MY21_Connected_Services_Table.pdf  
  Read 2026-11-25 01:54 UTC. Used for: which tiers each model came with.
- Toyota Motor Sales, U.S.A., Inc. (2025, September 16). *Connected services terms of use*. https://www.toyota.com/content/dam/toyota/privacyvts/pdf/connected-services-terms-use.pdf  
  Read 2026-11-25 06:27 UTC. Used for: section 2, on services and modified software, and section 11 and Appendix 1, on the cars that lost features when Verizon's 3G network closed.
- Toyota Support. (n.d.). *Toyota App Suite sunset*. Retrieved November 25, 2026, from https://support.toyota.com/s/article/Toyota-App-Suite-Retirement?language=en_US  
  Read 2026-11-25 16:05 UTC, by the repo's owner in a browser: the page loads only by script, and fetches of it, live and from the Wayback Machine, gave an empty page. Used for: App Suite services stopping "on or around October 30, 2023"; the Corolla from 2012 to 2023 in its Continental US table; its Scout GPS Link list of select 2016 to 2018 models; the update to remove the App Suite icons "for certain models and model years".
- Toyota Tsusho Corporation. (n.d.). *Terms of use*. Retrieved November 25, 2026, from https://www.toyota-tsusho.com/english/disclosure.html  
  Read 2026-11-25 19:41 UTC. Used for: the company's name, "Toyota Tsusho Corporation", and that its terms speak of trademark rights "owned by TTC, its affiliated companies" and "other third parties" without naming a mark.
- Toyota UK. (2015, June 10). *Toyota Touch 2: Introduction*. Toyota UK Magazine. https://mag.toyota.co.uk/toyota-touch-2-faq/  
  Read 2026-11-25 19:05 UTC. Used for: the three tiers, Toyota Touch 2, Toyota Touch 2 with Go and Toyota Touch 2 with Go Plus, and what each adds. The byline reads "LEXUS UK", and the page shows a second date, 6 July 2026, with no label.
- Toyota UK. (2016, March 1). *Toyota Touch 2 with Go* [Press release]. Toyota Media Site. https://media.toyota.co.uk/toyota-touch-2-with-go/  
  Read 2026-11-25 19:05 UTC. Used for: the 2016 software upgrade for Toyota Touch 2 with Go, and TomTom real-time traffic and Google Street View among its services.

## Other pages

- Automotive Grade Linux. (n.d.-a). *Automotive Grade Linux*. Retrieved November 25, 2026, from https://www.automotivelinux.org/  
  Read 2026-11-25 04:03 UTC.
- Automotive Grade Linux. (n.d.-b). *Automotive Grade Linux* [GitHub organisation]. GitHub. Retrieved November 25, 2026, from https://github.com/automotive-grade-linux  
  Read 2026-11-25 03:46 UTC, through GitHub's API. Used for: the organisation's own description says its main code is at gerrit.automotivelinux.org.
- Automotive Grade Linux. (n.d.-c). *Gerrit Code Review*. Retrieved November 25, 2026, from https://gerrit.automotivelinux.org/gerrit/  
  Read 2026-11-25 04:03 UTC.
- Automotive Grade Linux. (n.d.-d). *LICENSE - agl-service-hvac - hvac service* [Source code file]. Automotive Linux git repositories. Retrieved November 25, 2026, from https://git.automotivelinux.org/apps/agl-service-hvac/tree/LICENSE  
  Read 2026-11-25 04:08 UTC, through Gerrit's REST interface; the page at this address at 04:39 UTC.
- Automotive Grade Linux. (n.d.-e). *LICENSE - flutter-ics-homescreen - New flutter-based homescreen implementation* [Source code file]. Automotive Linux git repositories. Retrieved November 25, 2026, from https://git.automotivelinux.org/apps/flutter-ics-homescreen/tree/LICENSE  
  Read 2026-11-25 04:08 UTC, through Gerrit's REST interface; the page at this address at 04:39 UTC.
- Automotive Grade Linux. (n.d.-f). *LICENSE - homescreen - AGL Home Screen reference implementation* [Source code file]. Automotive Linux git repositories. Retrieved November 25, 2026, from https://git.automotivelinux.org/apps/homescreen/tree/LICENSE  
  Read 2026-11-25 04:08 UTC, through Gerrit's REST interface; the page at this address at 04:39 UTC.
- Automotive Grade Linux. (n.d.-g). *LICENSE - meta-agl - meta-agl layer (core AGL)* [Source code file]. Automotive Linux git repositories. Retrieved November 25, 2026, from https://git.automotivelinux.org/AGL/meta-agl/tree/LICENSE  
  Read 2026-11-25 04:08 UTC, through Gerrit's REST interface; the page at this address at 04:39 UTC.
- Automotive Grade Linux. (n.d.-h). *Platform*. AGL Documentation. Retrieved November 25, 2026, from https://docs.automotivelinux.org/en/quillback/03_Architecture_Guides/02_Security_Blueprint/06_Platform/  
  Read 2026-11-25 06:14 UTC. Used for: the Security Blueprint names Smack as AGL's mandatory access control layer. The page is from the Quillback release's documentation.
- Automotive Grade Linux. (n.d.-i). *Repositories*. Automotive Linux git repositories. Retrieved November 25, 2026, from https://git.automotivelinux.org/  
  Read 2026-11-25 04:09 UTC. Used for: AGL's browsable index of its git repositories.
- cantcs. (2024). *HKG_Gen5W_ReverseEngineer* [Source code]. GitHub. https://github.com/cantcs/HKG_Gen5W_ReverseEngineer  
  Read 2026-11-25 01:50 UTC, through GitHub's API.
- Club-Lexus.ru. (n.d.). *Библиотеки и утилиты KIWI* [KIWI libraries and utilities] [File archive]. Retrieved November 25, 2026, from https://club-lexus.ru/fileserver/index.php?folder=3412  
  Read 2026-11-25 18:00 UTC. Used for: the list of KIWI tools for Lexus (a disc unpacker, command-line utilities, source code and a note on how navigation discs are compressed). The page says only registered users can download them. The files were not downloaded.
- CVE Program. (n.d.). *CNAsList.json* [Data file behind the list of partners on cve.org]. GitHub. Retrieved November 25, 2026, from https://github.com/CVEProject/cve-website/blob/dev/src/assets/data/CNAsList.json  
  Read 2026-11-25 21:39 UTC, through GitHub's API, from the `dev` branch of the CVE website's source. Used for: the Panasonic Holdings Corporation entry (its scope, that it lists a contact address, and a policy address on panasonic.com, which wasn't opened), and that none of the file's 570 entries has Toyota, Pioneer or Denso in its organisation name. The page this file feeds, https://www.cve.org/PartnerInformation/ListofPartners/partner/Panasonic_Holdings_Corporation, loads by script: a fetch at 21:41 UTC brought back an 880-byte shell, which isn't a read. Two pages on holdings.panasonic, found by a web search, answered 403 to a fetch at 21:38 UTC and were left alone.
- DENSO Corporation. (n.d.-a). *TOYOTA Free/Open Source Software Website* [Web page]. Retrieved November 25, 2026, from https://www.denso.com/global/en/opensource/ivi/toyota/  
  Read through a paste of the page's text, not directly: denso.com refuses automated requests. Pasted at 19:28 UTC (2:28 PM EST by the session clock). The address is the one a search result with the same title gives; it wasn't fetched. The paste had no link addresses. Used for: its sections and entries (Navigation, Display, Locator, Signage).
- DENSO Corporation. (n.d.-b). *LEXUS/TOYOTA Navigation* [Web page]. Retrieved November 25, 2026, from https://www.denso.com/global/en/opensource/ivi/toyota/navi_2013model/  
  Read through a paste of the page's text, not directly. Pasted at 19:31 UTC. Used for: its two entries, "LEXUS/TOYOTA Navigation (2015 Model or later)" and "(2013-14 Model)", each with a License Information and a Source Code link. The paste had no link addresses.
- DENSO Corporation. (n.d.-c). *Display* [Web page; title not recorded]. From a sub-page of the Toyota open source site above; its address wasn't given.  
  Read through a paste of the page's text, not directly. Pasted at 19:36 UTC. Used for: its three entries, "Lexus/TOYOTA Display (2019 Model or later)", "Lexus Display (2017 Model or later)" and "Lexus Display (2015 Model)", each with a License Information link and no Source Code link.
- DENSO Corporation. (n.d.-d). *sourcecode_to13001_00.zip* [Source code archive]. Downloaded by hand from the Navigation page above; the file's own address wasn't recorded.  
  Read 2026-11-25 19:31 UTC by its file list and by streaming parts of it. 397,129,935 bytes, 164 entries, SHA-256 `7b8519dcf6645dd73a4d9fff32adffa84bdd44be0fcc53890fcd748ceb92980b`, `unzip -t` clean. Used for: its contents (source RPMs under `PF/`, a Bluetooth `bt_hci.c`, a `pcie/` module), the kernel's spec file, and a search of every RPM's specs, patches and small source files for Toyota, Lexus, Entune and DENSO (19:46 UTC). Never run, and not in this repo. Which of the page's two entries it belongs to isn't stated; its name says 2013.
- DENSO Corporation. (n.d.-e). *sourcecode_to15001_00.zip* [Source code archive]. Downloaded by hand from the Navigation page above; the file's own address wasn't recorded.  
  Read 2026-11-25 19:31 UTC, the same way. 406,383,564 bytes, 158 entries, SHA-256 `c42ec8310ca5a1c05e5feb80eae2b3af1a25f86eba9548441ccdf9aaa4f6967f`, `unzip -t` clean. Never run, and not in this repo. Which entry it belongs to isn't stated; its name says 2015.
- DENSO Corporation. (n.d.-f). *license_to15001_00.txt* [Licence texts]. Saved by hand from the Display page above; the file's own address wasn't recorded.  
  Read 2026-11-25 19:42 UTC. 100,290 bytes, 1,960 lines, SHA-256 `c2cdfcb82ee08904908d69e44ba915dc9b57b2f3bd89b7007fc4eae0437a3267`. Used for: its eT-Kernel and BSD-style notices. A search result (secondhand) lists a Navigation licence file with this same name, `license_to15001_00.txt`, so the name can't place a file; the contents do, since this one holds eT-Kernel notices and no Intel ones. Not in this repo.
- DENSO Corporation. (n.d.-g). *license_to17001_00.txt* [Licence texts]. Saved by hand from the Display page above; the file's own address wasn't recorded.  
  Read 2026-11-25 19:42 UTC. 100,302 bytes, 1,966 lines, SHA-256 `218921283a4b706acd984defc65a1349467c87894340de89bc0f52ea2deba006`. Used for: the same notices as the 2015 file; the two differ by blank lines only. Not in this repo.
- DENSO Corporation. (n.d.-h). *license_to19001_00.txt* [Licence texts]. Saved by hand from the Display page above; the file's own address wasn't recorded.  
  Read 2026-11-25 19:39 UTC. 147,748 bytes, 2,520 lines, SHA-256 `f1ef9290a5b133212d1e11c5f94610084fdd95b42d3f8046f3e718292aca4975`. Used for: its T-Kernel credit and its 87 notice blocks (counted by the separator lines between them), mostly BSD-style with some ISC, Carnegie Mellon and RSA ones. Not in this repo.
- DENSO Corporation. (n.d.-i). *TOYOTA Free/Open Source Software Website: TOYOTA US PRIUS PRIME / PRIUS Navigation* [Web page]. Retrieved November 25, 2026, from https://www.denso.com/global/en/opensource/ivi/toyota/navi_2016model_us/  
  Read through a paste of the page's text, not directly. Pasted at 20:17 UTC. The address is the folder the zip and licence addresses sit under, and a search result gives it too; it wasn't fetched. Used for: its two entries, "TOYOTA US PRIUS PRIME / PRIUS Navigation(2019Model or later)" and "(2016-18 Model)", each with a License Information and a Source Code link, and the report that the 2019-or-later Source Code link answers 404.
- DENSO Corporation. (n.d.-j). *Toyota Multi Operation Touch* [Web page; title not recorded]. Retrieved November 25, 2026, from https://www.denso.com/global/en/opensource/ivi/tmot/  
  Read through a paste of the page's text, not directly. Pasted at 18:39 UTC. The title is the page's first heading in the paste. The address is the one given with the paste; it wasn't fetched. The paste had no link addresses. Used for: its eight entries, among them Highlander, Venza and Mirai.
- DENSO Corporation. (n.d.-k). *license.txt and license2.txt* [Licence texts]. Retrieved November 25, 2026, from https://www.denso.com/global/en/-/media/Global/opensource/tm/toyota/license.txt and https://www.denso.com/global/en/-/media/Global/opensource/tm/toyota/license2.txt  
  Both addresses were given by hand at 18:37 UTC (each carried a `rev` and a `hash` in its query, left off here); neither was fetched. Two texts were pasted, one after the other with a stray `&` between them (the paste's record in the session transcript is stamped 18:37 UTC), and the paste doesn't say which address each came from. The first runs from paste line 4 to 8,502, the second from line 8,508 to 20,896. Read from a scratch copy taken out of the session transcript at 20:47 UTC, and its two parts counted separately before 20:58 UTC. Used for: their headings and licence names (QNX OS for Safety 2.1, NVIDIA DRIVE OS 5.1 QNX in the first and 5.2 QNX in the second, INTEGRITY RTOS) and the absence of Linux, Toyota, DENSO and Entune. The page the file belongs to, `https://www.denso.com/global/en/opensource/tm/toyota/`, wasn't pasted.
- denso-ten.com. (n.d.-a). *AVN Open Source Software Download Page* [Web page]. Retrieved November 25, 2026, from https://www.denso-ten.com/jp/support/source/eclipse/17/index.html  
  Read 2026-11-25 19:02 UTC. Used for: it lists AVN-S7 to AVN-P10 model numbers under an `eclipse` folder, none a Toyota name. These pages print no company name or date, so the site's address stands in as the author.
- denso-ten.com. (n.d.-b). *License information* [Web page]. Retrieved November 25, 2026, from https://www.denso-ten.com/support/source/oem/pvm/info-t2/  
  Read 2026-11-25 18:57 UTC. Used for: the page [OM62086U](sources.md#toyota-pages) prints on its Panoramic view monitor page. It holds notices for eT-Kernel, with no Linux named in what was read.
- denso-ten.com. (n.d.-c). *License-ALL-17CY-r1067.txt* [Licence texts]. Retrieved November 25, 2026, from https://www.denso-ten.com/support/source/oem/17/License-ALL-17CY-r1067.txt  
  Read 2026-11-25 19:02 UTC, and downloaded again at 19:05 UTC. 309,276 bytes, SHA-256 `8833ce9a0768bb9dbd5e9c124ac694293d8d8d090feed3e13e305a83cd46ef31`. Used for: GPL and other licence texts. It names no product and no Toyota model.
- denso-ten.com. (n.d.-d). *Open Source Software Download Page* [Web page]. Retrieved November 25, 2026, from https://www.denso-ten.com/support/source/oem/17/index.html  
  Read 2026-11-25 19:02 UTC. Used for: its two links, the licence text above and `OSS_SOFT_PACK.zip`. It names no product.
- denso-ten.com. (n.d.-e). *OSS_SOFT_PACK.zip* [Source code archive]. Retrieved November 25, 2026, from https://www.denso-ten.com/support/source/oem/17/OSS_SOFT_PACK.zip  
  Read 2026-11-25 19:02 UTC (its file list, by HTTP Range requests), downloaded at 19:05 UTC, and its kernel archive read from the zip between 19:05 and 19:07 UTC. 230,096,727 bytes, "last-modified" 19 June 2024 by the server, SHA-256 `d6d4a2cfae85b86209c4ae61d399238e6db63282c2f50df04aeb8378f96ebe5c`, `unzip -t` clean. Used for: 95 entries, 94 of them in `Open_SRC-17CY-r1067/` and one U-Boot archive; the kernel archive's file list, its root `Makefile`, its `ften` board, default configuration and device tree files and their copyright lines, and a search of every file under 8 MB in all 95 entries for Toyota, Lexus, Entune, Scion and other makers' names (19:12 to 19:15 UTC). Read only, never run, and not in this repo.
- denso-ten.com. (n.d.-f). *Licence information* [Web page]. Retrieved November 25, 2026, from https://www.denso-ten.com/support/source/oem/14f/index.html  
  Read 2026-11-25 19:03 UTC, and its server headers checked at 20:48 UTC (633,059 bytes, "last-modified" 19 June 2024). Used for: its licence text and its one download link, `sourcecode.zip`. The page names no product.
- denso-ten.com. (n.d.-g). *sourcecode.zip* [Source code archive]. Retrieved November 25, 2026, from https://www.denso-ten.com/support/source/oem/14f/sourcecode.zip  
  Its file list was read by HTTP Range requests at 20:48 UTC (549,186,084 bytes, 43,340 entries, "last-modified" 19 June 2024 by the server), and four members of it were read the same way: `kernel_src/Makefile`, `boot_src/Makefile`, `boot_src/board/fujitsuten/rma1_13PF/ftensign.c` and `rootfs_src/setupRootfs.sh`. The whole zip wasn't downloaded. Used for: its three top folders and sizes, the kernel version, the board folder and the `.ften_sign` constant. Read only, never run, and not in this repo.
- denso-ten.com. (n.d.-h). *Open Source Software Download Page* [Web page]. Retrieved November 25, 2026, from https://www.denso-ten.com/support/source/oem/gi3/index.html  
  Read 2026-11-25 19:03 UTC, and its server headers checked at 20:48 UTC (7,855 bytes, "last-modified" 18 December 2025). Used for: its four groups of numbers, the four licence-file addresses and the source sets (ten, nine and ten parts, for the first three groups; the fourth, `130218S`, has none listed). Four part files were checked by `HEAD` at 20:49 UTC (73,400,320 bytes each), and a guessed `130218S_part.tgz` answered 404. None was downloaded.
- denso-ten.com. (n.d.-i). *1351xx_oss_licenses_info.txt, 1331xxS_oss_licenses_info.txt, 131155_oss_licenses_info.txt and 130218S_oss_licenses_info.txt* [Licence texts]. Retrieved November 25, 2026, from https://www.denso-ten.com/support/source/oem/gi3/1351xx_oss_licenses_info.txt (and the three beside it)  
  Fetched at 20:48 UTC. 5,414,213, 2,291,124, 2,152,453 and 2,387,819 bytes, SHA-256 `27a20b965979b1fda7ae5ddd844b78b44a904f5ca42bc3dcfe45679ed99eeb05`, `c3ed720152868c3bf19c6aecc7ffde932ed8b96d1bdcef9ba3fa8ae0cc8f5f71`, `b927566119b64fc82ce07adf7f68ba2ffd3cd8b56738105ef3473c09b9a3c42c` and `1bdd3b968b77c87e980f86a3a6fc6fa27a3c1d1f8f722c32f240ffe7bc1d54ff`. Used for: their component headings (359, 179, 172 and 192, the first with its texts repeated in French, so 189 distinct) and the absence of Toyota, Lexus and Entune. Not in this repo.
- DENSO TEN Limited. (2025, October 2). *ドライブレコーダー ビューア(Windowsソフトウェア) セキュリティ上の問題(脆弱性)について* [About a security problem (vulnerability) in the drive recorder viewer (Windows software)]. https://www.denso-ten.com/jp/information/topics/2025/1002/  
  Read 2026-11-25 21:41 UTC. Used for: the only contact it gives is a help address for that product, and it links JVN#95806263. No desk for reporting a vulnerability is named on it.
- Electronic Specifier. (2011, September 13). *Harman delivers Touch & Go upgradeable multimedia system for Toyota European vehicles*. https://www.electronicspecifier.com/?p=131025  
  Read 2026-11-25 19:05 UTC. Used for: Harman "has developed the Toyota Touch & Go and Toyota Touch & Go Plus multimedia systems", and the system's debut on European models "including the all new Yaris". The byline is "News Desk".
- Exemptions to Prohibition Against Circumvention, 37 C.F.R. § 201.40 (2024). https://www.ecfr.gov/current/title-37/section-201.40  
  Read 2026-11-25 06:17 UTC. Used for: the vehicle repair, vehicle data and security research exemptions as they stood when read, and the section's history note.
- fail0verflow. (2014, May 12). *Enhancing the AVIC-5000NEX*. https://fail0verflow.com/blog/2014/enhancing-the-avic-5000nex/  
  Read 2026-11-25 06:32 UTC. Used for: an older aftermarket Pioneer unit's chip, system and locked card.
- Free Software Foundation. (1991). *GNU General Public License, version 2*. https://www.gnu.org/licenses/old-licenses/gpl-2.0.txt  
  Read 2026-11-25 06:17 UTC. Used for: sections 0 to 3 and 6.
- Free Software Foundation. (1999). *GNU Lesser General Public License, version 2.1*. https://www.gnu.org/licenses/old-licenses/lgpl-2.1.txt  
  Read 2026-11-25 06:17 UTC. Used for: section 6.
- gggggggg9910. (2026). *DiPlay-Pioneer* [Source code]. GitHub. https://github.com/gggggggg9910/DiPlay-Pioneer  
  Read 2026-11-25 01:44 UTC, through GitHub's API. Used for: the platform notes, https://github.com/gggggggg9910/DiPlay-Pioneer/blob/main/docs/PIONEER_HEADUNITS.md
- Google. (n.d.). *Trademark list*. Brand Resource Center. Retrieved November 25, 2026, from https://about.google/brand-resource-center/trademark-list/  
  Read 2026-11-25 20:26 UTC. Used for: "Android Auto™ smart driving companion application" in what the page heads an "Illustrative, non-exhaustive list of trademarks owned by Google LLC". It is Google's own list, not a register record.
- Greig, J. (2023, February 10). *No evidence of malicious access, Toyota says about serious bug exploited by outside researcher*. The Record. https://therecord.media/toyota-says-no-evidence-malicious-access-eaton-zveare  
  Read 2026-11-25 21:38 UTC. Used for: a Toyota spokesperson's statement that the company runs "a coordinated disclosure program to allow security researchers to report vulnerabilities", and the story's own line that the spokesperson pointed researchers to hackerone.com/toyota. The story is about a Toyota web app for suppliers, not a car.
- Harman Becker Automotive Systems GmbH. (2021, November 30). *EC declaration of conformity: HM Extension Unit* [Declaration of conformity]. HARMAN. https://www.harman.com/Compliance/TOYOTA%20%E2%80%93%20CY17%20HM%20Extension%20Unit%20%E2%80%93%20EU%20DoC%20%28all%20EU%20languages%20+%207%29_2021-11-30.pdf  
  Read 2026-11-25 19:01 UTC. SHA-256 `093962878c74329a19d1b29b84c051b7b98e31abf5a620ce7bbf2ba9651b0748`. Used for: 909,735 bytes and 60 pages; the product described as a "Media extension unit with GPS", model name "HM Extension Unit", customer "TOYOTA", type "HB T111 / HB T101", declared at Karlsbad on 30 November 2021. The English attachment lists a standard for satellite navigation receivers and none for Bluetooth or Wi-Fi. `CY17` is in the file's name and its PDF title only, and no Toyota system or car is named. The site leaves out part of its certificate chain, so a command-line client may refuse it where a browser doesn't. The file isn't in this repo.
- Harman Becker Automotive Systems GmbH. (2022, February 22). *EC declaration of conformity: CY20 DA LOWER* [Declaration of conformity]. HARMAN. https://www.harman.com/Compliance/DoC-RED_TOYOTA%20CY20_DA%20LOWER_multi-L_2022-02-22b.pdf  
  Read 2026-11-25 19:01 UTC. SHA-256 `f0c1c2c29b8f945c66f5d151d96a12a370de52f1ac3b0906dc9fc00116370332`. Used for: 1,077,271 bytes and 60 pages; the product described as a "Headunit with BT, WLAN, GNSS, FM, DAB", model name "CY20 DA LOWER", customer "TOYOTA", type "T174", declared at Karlsbad on 22 February 2022. No Toyota system or car is named. The site leaves out part of its certificate chain, so a command-line client may refuse it where a browser doesn't. The file isn't in this repo.
- Harman Becker Automotive Systems GmbH. (2023, July 12). *EC declaration of conformity: 23MM EU T0 LOWER* [Declaration of conformity]. HARMAN. https://www.harman.com/Compliance/TOYOTA%20-%2023MM%20EU%20T0%20LOWER%20-%20EU%20DoC.pdf  
  Read 2026-11-25 19:01 UTC. SHA-256 `49a03f91a09d8962bfb84aaa7522396cd9cefdadf376703513e63893b6901ed0`. Used for: 2,076,386 bytes and 60 pages; the product described as a "Headunit with FM, DAB, WLAN, GNSS, BT", model name "23MM EU T0 LOWER", customer "TOYOTA", type "T257,T258", declared at Karlsbad on 12 July 2023. No Toyota system or car is named. The site leaves out part of its certificate chain, so a command-line client may refuse it where a browser doesn't. The file isn't in this repo.
- Hilliard, J. (2019, November 1). *Toyota offers Apple CarPlay, Android Auto retrofit*. GoAuto. https://goauto.com.au/news/toyota/toyota-offers-apple-carplay-android-auto-retrofit/2019-11-01/80597.html  
  Read 2026-11-25 19:05 UTC. Used for: the Australian retrofit's cut-off dates (Corolla from 15 August 2018, Camry from 21 November 2017, Prius from 12 March 2019, RAV4 from 8 May 2019, HiAce from 28 May 2019), its $199 price for Corolla, Camry and Prius owners, and "with an upgrade of the Japanese brand's latest-generation infotainment system required".
- Innovation Platform Agency, Japan. (n.d.). *Information Security Early Warning Partnership*. Retrieved November 25, 2026, from https://www.ipa.go.jp/en/security/vulnerabilities/partnership.html  
  Read 2026-11-25 21:39 UTC. Used for: a finder reports to IPA and, for a software product, JPCERT/CC contacts the developer; the report forms are marked "Japanese Only"; and the guideline covers "software products widely used in Japan". The page prints the agency's name as "Innovation Platform Agency, Japan (IPA)".
- JPCERT/CC & IPA. (2020, March 30). *JVNVU#99396686: A vulnerability in TOYOTA MOTOR's DCU (Display Control Unit)*. Japan Vulnerability Notes. https://jvn.jp/en/vu/JVNVU99396686/  
  Read 2026-11-25 03:39 UTC.
- JPCERT/CC & IPA. (2025, October 6). *JVN#95806263: The installers of DENSO TEN drive recorder viewer may insecurely load Dynamic Link Libraries*. Japan Vulnerability Notes. https://jvn.jp/en/jp/JVN95806263/  
  Read 2026-11-25 21:39 UTC. Used for: its credit lines, which say the finder reported the flaw to IPA and JPCERT/CC coordinated with the developer, and its vendor link to DENSO TEN Limited's notice.
- Kirloskar Proprietary Limited. (n.d.). *Kirloskar Group: Welcome to the official website of Kirloskar* [Home page]. Retrieved November 25, 2026, from https://kirloskar.com/  
  Read 2026-11-25 19:44 UTC. Used for: "Mark "Kirloskar" used in any form as prefix or suffix is owned by Kirloskar Proprietary Limited (KPL)." It is the company's own statement. No register record for the mark was read, and the page doesn't mention Toyota Kirloskar Motor.
- LennartF22. (2025). *Pioneer AVH/AVIC firmware tools* [Source code]. GitHub. https://github.com/LennartF22/pioneer-firmware  
  Read 2026-11-25 05:27 UTC. Used for: the aftermarket Pioneer firmware package format, and that its builder has no decryption step. One package its README links, https://pioneer03.s3.amazonaws.com/firmware/AVH-Z9200BT_DAB_FW_Ver_107.zip, was read in place at 2026-11-25 06:34 UTC (SHA-256 `a1ebe0e2ec8aa7ee8708152ef1541bccb3438293c1398cb88b7f7f2ca212d7d2`). It isn't in this repo.
- Library of Congress, Copyright Office. (2024, October 28). Exemption to prohibition on circumvention of copyright protection systems for access control technologies. *Federal Register, 89*, 85437–85450. https://www.federalregister.gov/documents/2024/10/28/2024-24563/exemption-to-prohibition-on-circumvention-of-copyright-protection-systems-for-access-control  
  Read 2026-11-25 06:27 UTC. Used for: the 2024 rule's discussion of the vehicle repair, vehicle data and security research classes.
- *License-Information_CCU_2022.zip* [Licence texts]. (n.d.-a). Retrieved November 25, 2026, from https://www.denso.com/global/en/-/media/Global/opensource/ivi/toyota/navi_2022model_rev/License-Information_CCU_2022.zip  
  The address is the one the browser's download list gave, supplied by hand (its `rev` and `hash` query is left off); it wasn't fetched here. The file was saved with spaces in its name instead of hyphens. Which page section links to it isn't stated.
  Read 2026-11-25 19:58 UTC. 587,434 bytes, SHA-256 `d112f66f0e9f4bccdf9d0027322e54c251c51c29f2ad9786e8dbb686ae1abdf5`, `unzip -t` clean. It holds one text file, `License Information_CCU_2022.txt` (8,000,654 bytes, dated 21 September 2023 by the zip). Used for: its package list (744 lines ending `corei7_64`, Yocto-style names) and its mentions of QNX and DENSO. Not in this repo.
- *license_to16001_00.txt* [Licence texts]. (n.d.-e). Saved by hand from the 2016-18 entry of DENSO's Prius Prime and Prius Navigation page, as the maintainer says; the file's own address wasn't recorded.  
  Read 2026-11-25 20:24 UTC. 1,463,639 bytes, 28,069 lines, SHA-256 `5b40d146ab2278d6e9a4d85cc78fddb159605cda224ca41051e20a61dd961aa8`. Used for: its component headings, compared with `license_to16003_00.txt`. Not in this repo.
- *license_to16003_00.txt* [Licence texts]. (n.d.-d). Saved by hand from DENSO's Prius Prime and Prius Navigation page (the `navi_2016model_us` folder); the file's own address wasn't recorded.  
  Read 2026-11-25 20:12 UTC. 1,708,204 bytes, 31,725 lines, SHA-256 `9803a855613552573a8409d13ec8b6c16ab78bfc1c85b32938d447a839b80ed5`. Used for: its component headings, including the `Entune_Service` label and the SmartDeviceLink block, and a name check against `sourcecode_to16001_00.zip`. The page is tied to the file by the zip name `to16003` that answered 404 and by this file's name, not by anything printed in the file. Not in this repo.
- Linux Foundation. (n.d.-a). *The Linux mark*. Retrieved November 25, 2026, from https://www.linuxfoundation.org/legal/the-linux-mark  
  Read 2026-11-25 20:29 UTC. Used for: the attribution it asks for, "Linux® is the registered trademark of Linus Torvalds in the U.S. and other countries."
- Linux Foundation. (n.d.-b). *Trademarks*. Retrieved November 25, 2026, from https://www.linuxfoundation.org/legal/trademarks  
  Read 2026-11-25 20:26 UTC. Used for: "Automotive Grade Linux®" in the list headed "The Linux Foundation has the following registered trademarks in the United States and/or other countries". The page says it was last updated on November 19, 2024. It is the Foundation's own list, and no register record for that mark was read.
- Linux Foundation. (2017, May 31). *Automotive Grade Linux platform debuts on the 2018 Toyota Camry* [Press release]. https://www.linuxfoundation.org/press/press-release/automotive-grade-linux-platform-debuts-on-the-2018-toyota-camry  
  Read 2026-11-25 01:50 UTC.
- ludwig-v. (2026). *wireless-carplay-dongle-reverse-engineering* [Source code]. GitHub. https://github.com/ludwig-v/wireless-carplay-dongle-reverse-engineering  
  Read 2026-11-25 01:50 UTC, through GitHub's API.
- Murata, K. (n.d.). *Development of worldwide map data format (KIWI format) for car navigation system* (Paper IPC2001/F122) [Conference paper abstract]. FISITA. Retrieved November 25, 2026, from https://go.fisita.com/store/papers/IPC2001/F122  
  Read 2026-11-25 18:00 UTC. Used for: the abstract only (the paper is sold, and wasn't bought): Murata writes for Toyota, says Toyota and several navigation makers worked on KIWI from 1996, that version 1.22 dates from May 2000, and that they "have made the map format and specification open". The page prints no date; the code IPC2001 suggests 2001, which is unverified.
- National Highway Traffic Safety Administration. (2026). *Manufacturer communications* [Data set]. Retrieved November 25, 2026, from https://static.nhtsa.gov/odi/ffdd/tsbs/TSBS_RECEIVED_2015-2019.zip and https://static.nhtsa.gov/odi/ffdd/tsbs/TSBS_RECEIVED_2020-2024.zip  
  Read 2026-11-25 06:40 UTC. Used for: the flat-file sweep of Toyota's head unit bulletins. The field layout is at https://static.nhtsa.gov/odi/ffdd/tsbs/TSBS.txt
- NXP Semiconductors. (n.d.). *Terms of use*. Retrieved November 25, 2026, from https://www.nxp.com/pages/terms-of-use:TERMSOFUSE  
  Read 2026-11-25 20:26 UTC. Used for: its list of marks that "are trademarks of NXP B.V.", which doesn't name i.MX, and its own caution that "This list is not comprehensive". The page carries "© 2021 NXP B.V."
- onekey-sec. (2026). *unblob* (Version 26.6.4) [Computer software]. GitHub. https://github.com/onekey-sec/unblob  
  Run 2026-11-25 06:46 UTC, as a container image; the repository page itself wasn't opened. Used for: the attempt to carve the de-XOR'd navigation data; it recognised no standard format.
- optskug. (2026). *openpilot/etc. on Toyota/Lexus/Subaru with TSK/ECU Security Key/SecOC* [Source code]. GitHub. https://github.com/optskug/docs  
  Read 2026-11-25 05:35 UTC, through GitHub's API. Used for: the SecOC / ECU Security Key notes, including that the control-ECU protection is authentication rather than encryption.
- Pioneer Corporation. (n.d.-a). *製品脆弱性報告窓口* [Product vulnerability report desk]. Retrieved November 25, 2026, from https://jpn.pioneer/ja/support/purpose/contact/psirt/  
  Read 2026-11-25 21:38 UTC; pioneer.jp/ja/support/purpose/contact/psirt/, the address a web search gave, redirects to it. Used for: the page's English text ("To report vulnerabilities in our products, please use the form below.") and its links to a report form in Japanese and in English. The English form, https://form.jpn.pioneer/en/psirt/car/contact/, was fetched at 21:44 UTC: its page is titled "Reporting of Products Security Vulnerability Risk" and came back without the form's fields.
- Pioneer Corporation. (n.d.-b). *Source code license*. Retrieved November 25, 2026, from https://www.oss-pioneer.com/car2/nt/0003/  
  Read 2026-11-25 04:32 UTC. Used for: the address on the head unit's Software Information screen, which the screen gives as `http://www.oss-pioneer.com/car2/nt/0003/`.
- Pioneer Corporation. (2019, August 1). *Car Navigation source code: GPL/LGPL source code* [Source code]. https://www.oss-pioneer.com/car2/nt/0003/files/index.html  
  Read 2026-11-25 04:32 UTC. Used for: the file list. It has a "Version 1.000 or later" set dated 1 July 2018 and a "Version 2.000 or later" set dated 1 August 2019. Files read: `PF.zip`, `PF_ReadMe.zip`, `App_ReadMe.zip` and `App_ReadMe_v2.zip`. Read again from 2026-11-25 06:06 UTC, inside `PF.zip`: each board's kernel settings, Pioneer's `meta-pioneer` layer, U-Boot's files for the Dione board, the Dione device tree, and the `imgutil` and `snapshot` sources. The same list is at https://www.oss-pioneer.com/car2/nt/0001/files/index.html and a shorter one at https://www.oss-pioneer.com/car2/nt/0002/files/index.html, both read at 2026-11-25 06:06 UTC. Downloaded again at 2026-11-25 15:22 UTC and read at 15:23 UTC (625,530,194 bytes, SHA-256 `e52146016843a35329b6ddf94588280c016512e9277648d904f5103aad47907b`), inside the `dione` tarball: the 2017 copies of Alt's and Dione's device trees and U-Boot files. `App.zip` and `App_v2.zip` were fetched from the same folder at 2026-11-25 20:34 UTC (506,292,856 bytes, SHA-256 `9111ac775ae6b6d4eb973d6cdb1a0196d5dbee67e38447d001c08f301e9255ed`, and 507,004,855 bytes, SHA-256 `7fd7e73c1b8baf4166c969b2ca9008e1b87970ab98a9f3b758ad3773c9891482`; both sizes match what the server reports, and `unzip -t` is clean on both), after their file lists were read by HTTP Range requests at 20:33 UTC. They were unpacked in a scratch folder outside the repo and searched between 20:34 and 20:41 UTC, nothing run, then searched again one level into their nested archives (Qt's source tarball opened, 14 small ones not) before 20:58 UTC. Used for: what the apps archives hold, and the branch names in five libraries' git `FETCH_HEAD` files. The licence files and source headers of iptables 1.4.21, libsoup 2.45.3 and soxr 0.1.2 were read from the unpacked `App_v2.zip` in the same window. The Dione tarball inside `PF.zip` was read again in the same window for the kernel's E2 pin tables (`drivers/pinctrl/sh-pfc/pfc-r8a7794.c`), Dione's `dione.c` pin writes, and U-Boot's `lib/iauto_bootcmd.c`, `common/cmd_bootm.c`, `common/main.c`, `common/env_common.c` and `include/configs/dione.h`, and for the `simple-mtpfs` recipe and licence file.
- profi-max. (2024). *CD-I_ADPCM_audio_codec_KIWI_122* [Source code]. GitHub. https://github.com/profi-max/CD-I_ADPCM_audio_codec_KIWI_122  
  Read 2026-11-25 04:04 UTC, through GitHub's API. Read again from 2026-11-25 18:00 UTC, through GitHub's API. Used for: the README, which calls `VOICEDAT.KWI` a Toyota navigation file in KIWI 1.22; and `kiwi122_voice_data_frame.pdf`, which the README points to as the `VOICEDAT.KWI` file format. It is five pages headed "Input for ISO Physical Storage Format" and covers only the voice data frame; the word KIWI doesn't appear in its text, and neither does `RPRO` (read as text from 18:01 UTC, in a scratch folder outside the repo).
- RUVDS.com. (2020, July 30). *Как расшифровать прошивку автомобиля в неизвестном формате* [How to decrypt a car's firmware in an unknown format]. Habr. https://habr.com/ru/companies/ruvds/articles/513036/  
  Read 2026-11-25 03:35 UTC. Used for: the reverse-engineered obfuscation and LZF compression on a Toyota ECU calibration file. The page's metadata doesn't name an individual author.
- sgayou. (2020). *subaru-starlink-research* [Source code]. GitHub. https://github.com/sgayou/subaru-starlink-research  
  Read 2026-11-25 01:50 UTC, through GitHub's API.
- shihabal3amri. (2026). *DiPlay* [Source code]. GitHub. https://github.com/shihabal3amri/DiPlay  
  Read 2026-11-25 01:50 UTC, through GitHub's API.
- *Source-Code_CCU_2022.zip* [Source code archive]. (n.d.-b). Retrieved November 25, 2026, from https://www.denso.com/global/en/-/media/Global/opensource/ivi/toyota/navi_2022model_rev/Source-Code_CCU_2022.zip  
  The address is the one the browser's download list gave, supplied by hand (its `rev` and `hash` query is left off); it wasn't fetched here. The file was saved with spaces in its name instead of hyphens. Which page section links to it isn't stated.
  Read 2026-11-25 19:58 UTC, by its file list. 731,663,227 bytes, 193 entries, SHA-256 `1086f05c2487f0ee57e3fddf16a9e5c4c617042295262f44c64d5fde63aeabb6`, `unzip -t` clean. Used for: its folders and file names. Never run, and not in this repo.
- *sourcecode_to16001_00.zip* [Source code archive]. (n.d.-c). Retrieved November 25, 2026, from https://www.denso.com/global/en/-/media/Global/opensource/ivi/toyota/navi_2016model_us/files/sourcecode_to16001_00.zip  
  The address is the one the browser's download list gave, supplied by hand (it carried a `rev` and a `hash` in its query, left off here); it wasn't fetched here, and which page section links to it isn't stated.
  Read 2026-11-25 19:58 UTC, by its file list, and at 19:59 UTC a search of its RPMs' specs, patches and small source files for Toyota, Lexus, Entune and DENSO. 370,151,876 bytes, 117 entries, SHA-256 `55efb9b139e039eb326df0ed317551322142e1923388eb7b5f2700dc4425774a`, `unzip -t` clean. Used for: its contents, and the kernel RPM's spec and patch names. Never run, and not in this repo.
- Tencent Keen Security Lab. (2020, March 30). *Tencent Keen Security Lab: Experimental security assessment on Lexus cars*. Keen Security Lab Blog. https://keenlab.tencent.com/en/2020/03/30/Tencent-Keen-Security-Lab-Experimental-Security-Assessment-on-Lexus-Cars/  
  Read 2026-11-25 03:34 UTC.
- Toyota Corolla Forum. (2019a, October 30). *Navigationssoftware-Update der Multimedia Extension Unit* [Navigation software update of the Multimedia Extension Unit] [Forum thread, page 1]. https://www.toyota-corolla-forum.de/forum/thread/129-navigationssoftware-update-der-multimedia-extension-unit/  
  Read 2026-11-25 19:36 UTC. Used for: an owner's guide that says the Technical Service Bulletins are looked up on Toyota-Tech.eu with an account and a valid subscription. It is an owner's guide, not a Toyota page.
- Toyota Corolla Forum. (2019b, November 5). *Software / Kartenupdates für die MEU & DCU des Toyota Corolla MM17 / MM19* [Software and map updates for the MEU and DCU of the Toyota Corolla MM17 / MM19] [Forum thread]. https://www.toyota-corolla-forum.de/forum/thread/135-software-kartenupdates-f%C3%BCr-die-meu-dcu-des-toyota-corolla-mm17-mm19/  
  Read 2026-11-25 19:36 UTC. Used for: one owner's list of Toyota Motor Europe service bulletins by number, date and title, kept up to March 2021 by its own note. From it: the titles that name Panasonic for the DCU, the title of BE-00439T-TME, "(Panasonic, Harman) 19MM Retrofit", listed with release dates of 21 September 2020 and 19 November 2020; MM17 for 2019 model year Corollas with MM19 for 2020; and its own examples of a DCU's Model ID, `17TDT1EU-DA01`, and an MEU's, `17TMT2EU-FA00`. It is an owners' forum, not a Toyota page, and the bulletins themselves weren't read. No poster is named here.
- Toyota Corolla Forum. (2019c, December 27). *Navigationssoftware-Update der Multimedia Extension Unit* [Navigation software update of the Multimedia Extension Unit] [Forum thread, page 6]. https://www.toyota-corolla-forum.de/forum/thread/129-navigationssoftware-update-der-multimedia-extension-unit/?pageNo=6  
  Read 2026-11-25 19:36 UTC. Used for: a post that quotes bulletin BE-00200T-TME, "Toyota Touch 2 (MM17) - Software fixes for DCU (Panasonic) - Running Change 1", on the DCU "made by Panasonic". The same post wonders, with a question mark, whether that bulletin was meant for other markets; the bulletin list above files it under Corollas up to model year 2020. The bulletin itself wasn't read.
- Toyota Corolla Forum. (2021, May 17). *Apple Car Play und Android Auto per SW Update?* [Apple CarPlay and Android Auto by software update?] [Forum thread, page 116]. https://www.toyota-corolla-forum.de/forum/thread/48-apple-car-play-und-android-auto-per-sw-update/?pageNo=116  
  Read 2026-11-25 19:36 UTC. Used for: an owner's post of 23 August 2021 with the IDs read from a car after the retrofit, `17TDT1EU-DA31` and `17TMT2EU-FA10`; a post of 17 May 2021 that gives the ID before it only roughly, as "something like 17TDT1EU-DA01"; and posts that call the retrofit a software upgrade loaded from USB. These are owners' reports, not Toyota's words.
- Toyota Entune. (2025, March 12). In *Wikipedia*. https://en.wikipedia.org/w/index.php?title=Toyota_Entune&oldid=1280150750  
  Read 2026-11-25 03:48 UTC. Used for: the revision behind https://en.wikipedia.org/wiki/Toyota_Entune
- Toyota Motor Corporation. (2020, March 30). *Toyota acknowledges Tencent Keen Security Lab's initiatives for improving automotive cybersecurity* [Press release]. https://global.toyota/en/newsroom/corporate/32120629.html  
  Read 2026-11-25 03:39 UTC. Used for: Toyota's statement on Keen Security Lab's assessment.
- *Tuning Entune: Exploiting hidden features of your car's computer* [Listing of a talk at Texas Cyber Summit 2019]. (n.d.). infocondb.org. https://infocondb.org/con/texas-cyber-summit/texas-cyber-summit-2019/ch-2028-tuning-entuner-exploiting-hidden-features-of-your-cars-computer  
  Read 2026-11-25 06:37 UTC, from the Internet Archive's copy of 10 June 2026, because the page itself timed out every time it was opened. Used for: the talk's date, length, presenter and summary. The archived copy: http://web.archive.org/web/20260610191758/https://infocondb.org/con/texas-cyber-summit/texas-cyber-summit-2019/ch-2028-tuning-entuner-exploiting-hidden-features-of-your-cars-computer
- U.S. Copyright Office. (n.d.). *Chapter 12: Copyright protection and management systems* (Circular 92). Retrieved November 25, 2026, from https://www.copyright.gov/title17/92chap12.html  
  Read 2026-11-25 06:19 UTC. Used for: 17 U.S.C. 1201, sections (a), (f) and (j).
- Zero Day Initiative. (2025, January 20). *Looking at the attack surfaces of the Pioneer DMH-WT7600NEX IVI*. https://www.thezdi.com/blog/2025/1/16/looking-at-the-attack-surfaces-of-the-pioneer-dmh-wt7600nex-ivi  
  Read 2026-11-25 06:32 UTC. Used for: an aftermarket Pioneer unit's storage layout and update format.

## Chip manuals

Used on the [chips](chips.md) page. The documents themselves aren't kept in this repo. The letters after a year follow APA's title order. Documents that couldn't be opened have no entry of their own; the page that lists each one is cited instead.

- eLinux.org contributors. (2016, August 4). *R-Car/Boards/SILK*. eLinux.org. http://web.archive.org/web/20190921181726/https://www.elinux.org/R-Car/Boards/SILK  
  Read 2026-11-25 15:25 UTC, as the Internet Archive's copy of 21 September 2019; the live page asks a browser to pass a bot check. Used for: SILK's hardware list and its links to Renesas's SILK documents, among them the circuit manual `R-Car_E2_ADB_CIRCUIT_REV2.4.pdf` and the hardware manual rev 2.02, which now answer 404 and which the Internet Archive holds only as redirects and 404 pages.
- eLinux.org contributors. (2017, November 10). *R-Car/Boards/Alt*. eLinux.org. http://web.archive.org/web/20201126133124/https://www.elinux.org/R-Car/Boards/Alt  
  Read 2026-11-25 15:25 UTC, as the Internet Archive's copy of 26 November 2020. Used for: Alt's debug serial port and its settings, 115200 8N1.
- Linux kernel contributors. (2026). *Linux* (Commit 4dce97c) [Source code]. GitHub. https://github.com/torvalds/linux/tree/4dce97c6c265544342e716e62fd24bbb232590c5  
  Read 2026-11-25 06:47 UTC, through GitHub's API. Used for: which chips share a pin-control file (`drivers/pinctrl/renesas/Makefile`), the chip names in `drivers/pinctrl/renesas/Kconfig` and `Documentation/devicetree/bindings/soc/renesas/renesas.yaml`, and the first lines of `pfc-r8a7791.c` and `pfc-r8a7794.c`. Read from the master branch through GitHub's API; `4dce97c` was its newest commit when checked. Alt's and SILK's device trees, `arch/arm/boot/dts/renesas/r8a7794-alt.dts` and `r8a7794-silk.dts`, were read at 2026-11-25 15:22 UTC, when `4dce97c` was still the newest commit.
- NXP Semiconductors. (n.d.-a). *i.MX 6DualLite* [Product page]. Retrieved November 25, 2026, from https://www.nxp.com/products/i.MX6DL  
  Read 2026-11-25 06:47 UTC. Used for: the reference manual IMX6SDLRM, Rev 5, 22 May 2020, marked "Account Required". Read through a fetch tool, not directly.
- NXP Semiconductors. (n.d.-b). *i.MX 6Quad* [Product page]. Retrieved November 25, 2026, from https://www.nxp.com/products/i.MX6Q  
  Read 2026-11-25 06:49 UTC. Used for: the reference manual IMX6DQRM, Rev 6, 22 May 2020, marked "Account Required". Read through a fetch tool, not directly.
- NXP Semiconductors. (2018a, November). *i.MX 6Dual/6Quad automotive and infotainment applications processors* (Document No. IMX6DQAEC, Rev. 6) [Data sheet]. https://www.nxp.com/docs/en/data-sheet/IMX6DQAEC.pdf  
  Read 2026-11-25 06:49 UTC. Used for: core counts, the package, the boot ROM and the boot sources (section 5.2). 170 pages.
- NXP Semiconductors. (2018b, November). *i.MX 6Solo/6DualLite automotive and infotainment applications processors* (Document No. IMX6SDLAEC, Rev. 9) [Data sheet]. https://www.nxp.com/docs/en/data-sheet/IMX6SDLAEC.pdf  
  Read 2026-11-25 06:47 UTC. Used for: core counts, the package, the boot ROM and the boot sources (section 5.2). 169 pages.
- Renesas Electronics Corporation. (n.d.-a). *R-Car E2* [Product page]. Retrieved November 25, 2026, from https://www.renesas.com/en/products/r-car-e2  
  Read 2026-11-25 06:46 UTC. Used for: "Product No.: R-Car E2 (R8A7794)", and the link to the E2 manual.
- Renesas Electronics Corporation. (n.d.-b). *R-Car M2* [Product page]. Retrieved November 25, 2026, from https://www.renesas.com/en/products/r-car-m2  
  Read 2026-11-25 06:46 UTC. Used for: "Product No.: R8A7791". Its HTML links no documents.
- Renesas Electronics Corporation. (2014, November 18). *R-Car E2 Application Development Board hardware manual* (Document No. RTP0RC7794LCB00011S, Rev. 1.01) [Preliminary]. silo.tips. https://silo.tips/download/r-car-e2-application-development-board-hardware-manual  
  Read 2026-11-25 15:29 UTC, as the page text silo.tips shows, not as a PDF and not from Renesas's own site. Used for: SILK's boot-device table for MD3 to MD1 and its own setting, its flash and eMMC chips, and its debug serial port. No ball numbers.
- Renesas Electronics Corporation. (2015, October 1). *R-Car E2 user's manual: Hardware* (Document No. R01UH0609EJ0110, Rev. 1.10). https://www.renesas.com/en/document/mah/r-car-e2-users-manual-hardware  
  Read 2026-11-25 06:46 UTC. Used for: the E2's blocks, memory, boot pins, package and power, what needs an NDA, and the list of related Renesas manuals. 138 pages. Fetched again as a PDF and searched, finishing by 2026-11-25 20:41 UTC (1,153,187 bytes, SHA-256 `fa8a1380443888af7a5b61013350657f649e2e5a33703fe3a7d57e4e8ea90543`) and searched for SCIF0: the pin list (p. 4-24), the pin controller's `GPSR` rows (p. 5-12) and its `IP8` options (p. 5-36).
- Renesas Electronics Corporation. (2016a, September 30). *RZ/G series user's manual: Hardware* (Document No. R01UH0543EJ0100, Rev. 1.00). https://www.renesas.com/en/document/mah/rzg-series-users-manual-hardware  
  Read 2026-11-25 07:02 UTC. Used for: the contents and section 18, booting. It comes as a zip holding one 4,019-page PDF.
- Renesas Electronics Corporation. (2016b, September 30). *RZ/G1E user's manual: Hardware* (Document No. R01UH0544EJ0100, Rev. 1.00). https://www.renesas.com/en/document/mah/rzg1e-users-manual-hardware  
  Read 2026-11-25 06:52 UTC. Used for: the block diagram, the CPU entry, the ball map's existence and the mode-pin table. 141 pages.
- Renesas Electronics Corporation. (2016c, September 30). *RZ/G1M user's manual: Hardware* (Document No. R01UH0626EJ0100, Rev. 1.00). https://www.renesas.com/en/document/mah/rzg1m-users-manual-hardware  
  Read 2026-11-25 07:02 UTC. Used for: the block diagram and the package. 184 pages.
- Renesas Electronics Corporation. (2016d, September 30). *RZ/G1N user's manual: Hardware* (Document No. R01UH0628EJ0100, Rev. 1.00). https://www.renesas.com/en/document/mah/rzg1n-users-manual-hardware  
  Read 2026-11-25 07:13 UTC. Used for: its number and date. Only the cover was read. 172 pages.
- U-Boot contributors. (2026). *U-Boot* (Commit ece349a) [Source code]. GitHub. https://github.com/u-boot/u-boot/tree/ece349ade2973e220f524ce59e59711cc919263f  
  Read 2026-11-25 15:22 UTC, through GitHub's API, from its GitHub mirror. Used for: Alt's and SILK's board files, `board/renesas/alt/alt.c`, `board/renesas/silk/silk.c`, their `configs/*_defconfig`, `include/configs/*.h` and `arch/arm/dts/*-u-boot.dts`. `ece349a`, dated 6 July 2026, was the newest commit on master when checked.

## FCC filings

Read on fccid.io, which mirrors the FCC's records. For each one: the listing page, the label exhibit and the user manual exhibit, unless its entry says otherwise.

- Continental Automotive Systems, Inc. (2015, October 14). *Module with multi-band LTE and WCDMA, FCC ID LHJ-TVN* [Equipment authorization filing]. Federal Communications Commission. https://fccid.io/LHJ-TVN  
  Read 2026-11-25 04:32 UTC. Used for: the FCC ID in the printed manual's Toyota Entune chapter, which is the cellular module's.
- fccid.io. (n.d.). *Pioneer Corporation FCC ID applications (AJD)*. Retrieved November 25, 2026, from https://fccid.io/AJD  
  Read 2026-11-25 03:39 UTC. Used for: Pioneer's other filings, for the dates.
- Murata Manufacturing Co., Ltd. (2016, January 21). *Communication module, FCC ID VPYLB1CL* [Equipment authorization filing]. Federal Communications Commission. https://fccid.io/VPYLB1CL  
  Read 2026-11-25 07:55 UTC. Used for: who makes the radio module in AJDK114 and AJDK115. Listing page only.
- Panasonic Corporation of North America. (2013, July 4). *Bluetooth module assy, FCC ID ACJ932YEAP01A727* [Equipment authorization filing]. Federal Communications Commission. https://fccid.io/ACJ932YEAP01A727  
  Read 2026-11-25 06:38 UTC. Used for: what the FCC ID in manual OM52L19U belongs to.
- Pioneer Corporation. (2016a, October 18). *Main unit, FCC ID AJDK099* [Equipment authorization filing]. Federal Communications Commission. https://fccid.io/AJDK099  
  Read 2026-11-25 03:40 UTC.
- Pioneer Corporation. (2016b, October 18). *Test report(DSS), FCC ID AJDK099* [Equipment authorization filing exhibit]. Federal Communications Commission. https://fccid.io/AJDK099/Test-Report/Test-report-DSS-3167002  
  Read 2026-11-25 07:47 UTC. Used for: whether it names the radio module.
- Pioneer Corporation. (2016c, October 18). *Test report(DTS), FCC ID AJDK099* [Equipment authorization filing exhibit]. Federal Communications Commission. https://fccid.io/AJDK099/Test-Report/Test-report-DTS-3167033  
  Read 2026-11-25 07:47 UTC. Used for: whether it names the radio module.
- Pioneer Corporation. (2017a, February 8). *Main unit, FCC ID AJDK101* [Equipment authorization filing]. Federal Communications Commission. https://fccid.io/AJDK101  
  Read 2026-11-25 03:40 UTC.
- Pioneer Corporation. (2017b, February 8). *Test report(DSS), FCC ID AJDK101* [Equipment authorization filing exhibit]. Federal Communications Commission. https://fccid.io/AJDK101/Test-Report/Test-report-DSS-3278824  
  Read 2026-11-25 07:47 UTC. Used for: sections 2 and 4: the unit, its radio, its country of mass production and what was on the test bench.
- Pioneer Corporation. (2017c, April 17). *Internal photos, FCC ID AJDK099* [Equipment authorization filing exhibit]. Federal Communications Commission. https://fccid.io/AJDK099/Internal-Photos/Internal-photos-3167038  
  Read 2026-11-25 07:47 UTC. Used for: the processor's lid and the memory chips.
- Pioneer Corporation. (2017d, August 3). *03 FCC Test Report_DSS, FCC ID AJDK102* [Equipment authorization filing exhibit]. Federal Communications Commission. https://fccid.io/AJDK102/Test-Report/03-FCC-Test-Report-DSS-3495347  
  Read 2026-11-25 07:47 UTC. Used for: sections 2 and 4: the unit, its Bluetooth radio, its country of mass production and what was on the test bench.
- Pioneer Corporation. (2017e, August 3). *03 FCC Test Report_DTS, FCC ID AJDK102* [Equipment authorization filing exhibit]. Federal Communications Commission. https://fccid.io/AJDK102/Test-Report/03-FCC-Test-Report-DTS-3495366  
  Read 2026-11-25 07:47 UTC. Used for: sections 2 and 4: the Wi-Fi radio and its power settings.
- Pioneer Corporation. (2017f, August 3). *Main unit, FCC ID AJDK102* [Equipment authorization filing]. Federal Communications Commission. https://fccid.io/AJDK102  
  Read 2026-11-25 03:34 UTC.
- Pioneer Corporation. (2017g, August 7). *Internal photos, FCC ID AJDK101* [Equipment authorization filing exhibit]. Federal Communications Commission. https://fccid.io/AJDK101/Internal-Photos/Internal-photos-3278838  
  Read 2026-11-25 03:43 UTC. Used for: the internal photos for AJDK101: page 2, and, at 2026-11-25 07:52 UTC, the processor's lid in the close-up's own image file.
- Pioneer Corporation. (2017h, September 18). *03 FCC Test Report_DSS, FCC ID AJDK104* [Equipment authorization filing exhibit]. Federal Communications Commission. https://fccid.io/AJDK104/Test-Report/03-FCC-Test-Report-DSS-3567505  
  Read 2026-11-25 07:47 UTC. Used for: whether it names the radio module.
- Pioneer Corporation. (2017i, September 18). *03 FCC Test Report_DTS, FCC ID AJDK104* [Equipment authorization filing exhibit]. Federal Communications Commission. https://fccid.io/AJDK104/Test-Report/03-FCC-Test-Report-DTS-3567538  
  Read 2026-11-25 07:47 UTC. Used for: whether it names the radio module.
- Pioneer Corporation. (2017j, September 18). *Main unit, FCC ID AJDK104* [Equipment authorization filing]. Federal Communications Commission. https://fccid.io/AJDK104  
  Read 2026-11-25 03:40 UTC.
- Pioneer Corporation. (2018a, January 31). *04 (Short-Term Confidential) Internal Photo, FCC ID AJDK102* [Equipment authorization filing exhibit]. Federal Communications Commission. https://fccid.io/AJDK102/Internal-Photos/04-Short-Term-Confidential-Internal-Photo-3495380  
  Read 2026-11-25 03:43 UTC. Used for: the internal photos for AJDK102: page 2, and, at 2026-11-25 07:52 UTC, the processor's lid and memory chips in the close-up's own image file.
- Pioneer Corporation. (2018b, March 18). *04 (Short-Term Confidential) Internal Photo, FCC ID AJDK104* [Equipment authorization filing exhibit]. Federal Communications Commission. https://fccid.io/AJDK104/Internal-Photos/04-Short-Term-Confidential-Internal-Photo-3567534  
  Read 2026-11-25 07:47 UTC. Used for: the processor's lid and the memory chips.
- Pioneer Corporation. (2020a, July 9). *Car audio with Bluetooth/WLAN, FCC ID AJDK114* [Equipment authorization filing]. Federal Communications Commission. https://fccid.io/AJDK114  
  Read 2026-11-25 03:40 UTC. Used for: Pioneer's name for it, SA211, and its dates. Listing page only.
- Pioneer Corporation. (2020b, July 9). *Car audio with Bluetooth/WLAN, FCC ID AJDK115* [Equipment authorization filing]. Federal Communications Commission. https://fccid.io/AJDK115  
  Read 2026-11-25 03:40 UTC. Used for: Pioneer's name for it, SN211, and its dates. Listing page only.
- Pioneer Corporation. (2021a, January 5). *04 Short-Term Confidential_Internal Photo, FCC ID AJDK115* [Equipment authorization filing exhibit]. Federal Communications Commission. https://fccid.io/AJDK115/Internal-Photos/04-Short-Term-Confidential-Internal-Photo-4792932  
  Read 2026-11-25 07:47 UTC. Used for: the processor's lid and the radio module.
- Pioneer Corporation. (2021b, January 6). *04 Short-Term Confidential_Internal Photo, FCC ID AJDK114* [Equipment authorization filing exhibit]. Federal Communications Commission. https://fccid.io/AJDK114/Internal-Photos/04-Short-Term-Confidential-Internal-Photo-4798973  
  Read 2026-11-25 07:47 UTC. Used for: the processor's lid and the radio module.

## Trademark records

- United States Patent and Trademark Office. (n.d.). *Trademark Status and Document Retrieval* [Database]. Retrieved November 25, 2026, from https://tsdr.uspto.gov/  
  Read 2026-11-25 between 19:42 and 20:25 UTC, one status page per record. The table gives each time and links each page. Each record was found by a web search for the mark and its owner, or in one case from the TMview list, then read on the register itself. The register wasn't searched by name, so other records for the same word, live or dead, may exist. Owners are as the register prints them, and addresses and representatives are left out.

| Mark | Record | Owner as printed | Status | Read (UTC) | Notes |
|---|---|---|---|---|---|
| ALEXA | [Reg. 6511645](https://tsdr.uspto.gov/statusview/rn6511645) | AMAZON TECHNOLOGIES, INC. | Live, registered 5 October 2021 | 20:23 |  |
| AMAZON | [Reg. 4907371](https://tsdr.uspto.gov/statusview/rn4907371) | Amazon Technologies, Inc. | Live, registered 1 March 2016 | 20:23 |  |
| ANDROID | [Reg. 4692657](https://tsdr.uspto.gov/statusview/rn4692657) | GOOGLE LLC | Live, registered 24 February 2015 | 20:23 |  |
| APPLE CARPLAY | [Reg. 5453800](https://tsdr.uspto.gov/statusview/rn5453800) | Apple Inc. | Live, registered 24 April 2018 | 20:23 |  |
| ARM | [Reg. 5692670](https://tsdr.uspto.gov/statusview/rn5692670) | Arm Limited | Live, registered 5 March 2019 | 20:22 |  |
| BLUETOOTH | [Reg. 2909356](https://tsdr.uspto.gov/statusview/rn2909356) | BLUETOOTH SIG, INC. | Live, registered 14 December 2004 | 20:24 | A certification mark. |
| CLARION | [Reg. 5759348](https://tsdr.uspto.gov/statusview/rn5759348) | FAURECIA CLARION ELECTRONICS CO., LTD. | Live, registered 21 May 2019 | 19:42 |  |
| CORTEX | [Reg. 3336098](https://tsdr.uspto.gov/statusview/rn3336098) | ARM Limited | Live, registered 13 November 2007 | 20:22 |  |
| DENSO | [Reg. 3963936](https://tsdr.uspto.gov/statusview/rn3963936) | Denso Corporation | Live, registered 24 May 2011 | 20:21 |  |
| ENTUNE | [Reg. 4094402](https://tsdr.uspto.gov/statusview/rn4094402) | Toyota Jidosha Kabushiki Kaisha | Cancelled 12 August 2022, registered 31 January 2012 | 20:20 | Applied for 23 September 2010. Cancelled because no acceptable Section 8 declaration was filed. The TMview search below lists the word's other records. |
| FAURECIA | [Reg. 6920280](https://tsdr.uspto.gov/statusview/rn6920280) | FORVIA | Live, registered 13 December 2022 | 19:42 | A drawing that includes the word. The record gives the owner no legal form. |
| I.MX | [Serial 90406764](https://tsdr.uspto.gov/statusview/sn90406764) | NXP B.V. | Abandoned 3 September 2024 | 20:22 | An application, never registered. Abandoned after an appeal of the final refusal. |
| LEXUS | [Reg. 1574718](https://tsdr.uspto.gov/statusview/rn1574718) | TOYOTA JIDOSHA KABUSHIKI KAISHA | Live, registered 2 January 1990 | 20:20 |  |
| LINUX | [Reg. 1916230](https://tsdr.uspto.gov/statusview/rn1916230) | TORVALDS, LINUS | Live, registered 5 September 1995 | 20:24 | The US register only. The wording for other countries is the Linux Foundation's, under [other pages](#other-pages). |
| NXP | [Reg. 4255831](https://tsdr.uspto.gov/statusview/rn4255831) | NXP B.V. | Live, registered 11 December 2012 | 20:22 |  |
| PANASONIC | [Reg. 3425266](https://tsdr.uspto.gov/statusview/rn3425266) | PANASONIC HOLDINGS CORPORATION | Live, registered 13 May 2008 | 20:21 |  |
| PIONEER | [Reg. 1957015](https://tsdr.uspto.gov/statusview/rn1957015) | PIONEER CORPORATION | Live, registered 20 February 1996 | 20:20 |  |
| QNX | [Reg. 6805782](https://tsdr.uspto.gov/statusview/rn6805782) | BlackBerry Limited | Live, registered 2 August 2022 | 20:25 |  |
| QT | [Reg. 5127272](https://tsdr.uspto.gov/statusview/rn5127272) | The Qt Company Ltd | Live, registered 24 January 2017 | 20:25 |  |
| R-CAR | [Reg. 4716625](https://tsdr.uspto.gov/statusview/rn4716625) | RENESAS ELECTRONICS CORPORATION | Cancelled 17 October 2025, registered 7 April 2015 | 20:21 | Cancelled because no acceptable Section 8 declaration was filed. The TMview search below lists live registrations elsewhere. |
| RENESAS | [Reg. 5903568](https://tsdr.uspto.gov/statusview/rn5903568) | RENESAS ELECTRONICS CORPORATION | Live, registered 5 November 2019 | 20:21 |  |
| SUZUKI | [Reg. 1854587](https://tsdr.uspto.gov/statusview/rn1854587) | SUZUKI MOTOR CORPORATION (SUZUKI KABUSHIKI KAISHA) | Live, registered 20 September 1994 | 19:43 | For all-terrain four-wheeled motorcycles and their parts. |
| TELECHIPS | [Reg. 3499126](https://tsdr.uspto.gov/statusview/rn3499126) | Telechips Inc. | Live, registered 9 September 2008 | 19:43 |  |
| TOYOTA | [Reg. 843138](https://tsdr.uspto.gov/statusview/sn72273449) | TOYOTA JIDOSHA KABUSHIKI KAISHA | Live, registered 30 January 1968 | 20:20 | For automobiles and motor trucks. |
| TOYOTA TSUSHO NEXTY ELECTRONICS | [Reg. 6396789](https://tsdr.uspto.gov/statusview/sn87169984) | TOYOTA JIDOSHA KABUSHIKI KAISHA | Live, registered 22 June 2021 | 20:02 | The one row of the TMview list for "TOYOTA TSUSHO" that was checked against an office's own record. |
| WI-FI | [Reg. 2525795](https://tsdr.uspto.gov/statusview/rn2525795) | Wi-Fi Alliance | Live, registered 1 January 2002 | 20:24 | A certification mark. |
| YOCTO PROJECT | [Reg. 3984812](https://tsdr.uspto.gov/statusview/rn3984812) | The Linux Foundation | Live, registered 28 June 2011 | 20:24 |  |
| [Shield design] | [Reg. 5461890](https://tsdr.uspto.gov/statusview/rn5461890) | Toyota Tsusho Corporation | Live, registered 8 May 2018 | 19:44 | A red and gray shield with no words. The words "Toyota Tsusho" are covered by the TMview search below. |

- European Union Intellectual Property Office. (n.d.). *TMview* [Database]. Retrieved November 25, 2026, from https://www.tmdn.org/tmview/  
  Read on 2026-11-25 by the repo's owner in a browser, one search per line below. The site loads only by script, so each result list was read from the owner's copy, and each time is when that copy was handed over. Only the result lists were read, not each office's own record, apart from the one US row noted in the table above.
  - "ENTUNE", 20:36 UTC. Three of the rows for the word alone are Toyota's: registered in Australia (1423654, applied 10 May 2011, classes 9, 12 and 42) to "Toyota Motor Corporation Australia Limited"; ended in the US (85136328, applied 23 September 2010), which is the cancelled record in the table above; and expired in New Zealand (967712, applied 25 October 2012) under "TOYOTA JIDOSHA KABUSHIKI KAISHA (also trading as TOYOTA MOTOR CORPORATION)". The other rows for the word alone belong to other owners, among them registrations at the EU office, WIPO and Benelux to "Itility B.V.", and one each in China and Japan to two more companies. The copy held 30 rows, 16 of them for the word alone and the rest for longer or similar words. It may be one page of a longer list.
  - "R-CAR", 20:39 UTC. Renesas's rows: registered at the EU office (009554858, applied 26 November 2010, classes 7, 9, 16, 37, 40, 41 and 42) and in the UK (UK00909554858) to "Renesas Electronics Corporation"; in India (2046941, applied 29 October 2010) to "RENESAS ELECTRONICS CORPORATION"; and in China as seven registrations applied for on 12 October 2010 (8732269 to 8732273, 8732285 and 8732286), one class each. Two more are ended: the US one (85202967), which is the cancelled record in the table above, and one in the Republic of Korea. Other owners hold R-CAR too, among them a live US registration in class 6 to "Azenco US". The copy held 30 rows, which may be one page of a longer list, and none was from Japan.
  - "TOYOTA KIRLOSKAR MOTOR", 20:16 UTC. Three Indian registrations of the words TOYOTA KIRLOSKAR MOTOR, each applied for on 23 December 1999, shown as registered and due to expire on 23 December 2029, with the applicant printed as "TOYOTA KIRLOSKAR MOTOR PRIVATE LIMITED": 893588 in class 12, for vehicles, 893592 in class 16 and 893606 in class 34. The copy held these three rows, and whether the search returned more wasn't seen. India's own register wasn't read.
  - "TOYOTA TSUSHO", 20:01 UTC. 31 results by the list's own counts, 16 registered, 9 ended and 6 filed, from 16 offices, India's and Japan's among them. "TOYOTA TSUSHO" alone: registered in the Czech Republic (573501, applied 19 July 2021, classes 12 and 37) to "TOYOTA TSUSHO PRAHA s.r.o.", and ended in Peru, the Czech Republic and Slovakia. "TOYOTA TSUSHO NEXTY ELECTRONICS": registered to "TOYOTA JIDOSHA KABUSHIKI KAISHA", which several offices print with "(also trading as TOYOTA MOTOR CORPORATION)", in the US, Germany, Spain, the Czech Republic, the Philippines, Viet Nam and China, and to "TOYOTA TSUSHO CORPORATION" in India (3366571); filed by Toyota Tsusho Corporation in Malaysia and Mexico. "TOYOTA TSUSHO AUTOMARK": registered in Japan (2021044241 and 2023035488) to トヨタ自動車株式会社, Toyota Motor Corporation.

## Parts for sale

Listings for used head units and for the chips on the boards. The photos aren't in this repo.

- AH Parts Inc. (n.d.). *2020 Toyota Corolla radio & screen display assembly 86140-02A50* [Product listing]. Retrieved November 25, 2026, from https://ahparts.com/buy-used/2020-toyota-corolla-radio-screen-display-assembly-86140-02a50-8614002a50/439133-1  
  Read 2026-11-25 07:45 UTC. Used for: the last of its 24 photos, the unit's label: Toyota part 86140-12350, AVH-3198ZT, D172G, FCC ID AJDK102. The listing was marked sold.
- CD4Car. (n.d.). *2020 Toyota Corolla OEM multi media Bluetooth Car Play radio receiver with bezel* [Product listing]. Retrieved November 25, 2026, from https://www.cd4car.com/2020-toyota-corolla-oem-multi-media-bluetooth-car-play-radio-receiver-with-bezel/  
  Read 2026-11-25 07:45 UTC. Used for: the label photo, which reads the same four lines. Its photos are watermarked "Original Car Audio".
- LCSC Electronics. (n.d.-a). *H5TQ4G63CFR-RDC* [Product listing]. Retrieved November 25, 2026, from https://www.lcsc.com/product-detail/DDR-SDRAM_SK-HYNIX-H5TQ4G63CFR-RDC_C390898.html  
  Read 2026-11-25 07:58 UTC. Used for: the chip's size and kind, 4 Gbit DDR3 SDRAM.
- LCSC Electronics. (n.d.-b). *THGBMHG6C1LBAIL* [Product listing]. Retrieved November 25, 2026, from https://www.lcsc.com/product-detail/C391257.html  
  Read 2026-11-25 07:58 UTC. Used for: the chip's size and kind, 8 GB e-MMC 5.1.

## A real unit

- One update file from the owner portal, `17TDT0NA-EA00_1030.kwi`, read without running it from 2026-11-25 02:56 UTC. The file isn't in this repo.
- Photos of one 2020 Corolla's Software Update and Model Information screens, received 2026-11-25 02:45 UTC (when the files arrived). The photos aren't in this repo.
- The Corolla's own update file from the owner portal, `17TDT0NA-EA12_1010.kwi`, read without running it from 2026-11-25 03:09 UTC. The file isn't in this repo.
- Photos of the same unit during and after the update to 1010, received 2026-11-25 04:31 UTC (when the files arrived): the install screen, Software Update, Update History and Model Information. The photos aren't in this repo.
- Three photos and a two-minute video of that unit's Software Information screen, received 2026-11-25 04:31 UTC (when the files arrived). They aren't in this repo.
- Photos of pages from the Toyota Entune chapter of the car's printed owner's manual, OM12L73U, pages 219 and 220 among them, received 2026-11-25 04:31 UTC (when the files arrived). They aren't in this repo.
- The owner's look at the same unit's Setup menu, which has a Wi-Fi option, reported 2026-11-25 15:27 UTC.
- The navigation unit's update file from the owner portal, `17TMT2NA-DA02_0055.kwi`, read without running it from 2026-11-25 06:18 UTC. The file isn't in this repo.
