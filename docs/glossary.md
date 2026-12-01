# Glossary

The terms these notes lean on, in plain words. Each meaning is the one the linked page gives, and that page has the source. An entry says so where its meaning is worked out or secondhand, in the words of [the four grades](sources.md); the rest are read in a document or seen on a real unit.

- **AGL.** Automotive Grade Linux: an open source project hosted by the Linux Foundation, a Linux-based operating system and app framework that carmakers and suppliers build on together. Toyota adopted it for this generation, by the Linux Foundation's 2017 announcement. How much of it is in the shipped system is an open question ([software](software.md#automotive-grade-linux)).
- **Audio, Audio Plus, Premium Audio.** The three tiers of Entune 3.0 head unit. The first eight characters of the Model ID give the tier, though on the newer `19` units a `1` can also mean Audio with SiriusXM ([identify](identify.md#what-the-id-means)).
- **DCM.** The built-in cellular module ([identify](identify.md#seen-on-a-real-unit)).
- **DCU.** Display Control Unit, the main unit. Toyota's bulletins use the letters without spelling them out. The long name is from Keen Security Lab's write-up of a related Lexus unit ([identify](identify.md#what-the-id-means)).
- **Dione.** One of the four boards in Pioneer's source release, and the only one with an R-Car E2. The Corolla's Audio unit is probably Dione; that's worked out, not proven ([software](software.md#which-board-is-the-corollas-audio-unit)).
- **Entune 3.0.** Toyota's name for the head unit system in the US cars these notes cover, from about 2018 to 2022 ([README](../README.md)).
- **FCC ID.** The code on a US radio approval. A head unit with Bluetooth or Wi-Fi needs one, and the filing behind it is public ([identify](identify.md#fcc-ids)).
- **Head unit.** The unit in the dash with the screen and the radio.
- **`.kwi`.** The ending of an update file's name, as in `17TDT0NA-EA62_1010.kwi`: the Model ID, then the software version ([identify](identify.md#read-the-model-id)). Not every Toyota head unit takes one: a 2023 bulletin's update files are `rb_update` zips instead ([updates](updates.md#the-kwi-files)).
- **KIWI.** A map data format for car navigation that Toyota and several navigation makers began developing in 1996. The navigation update file's packed contents may be KIWI; that isn't confirmed ([updates](updates.md#under-the-xor-what-the-data-looks-like)).
- **MEU.** Multimedia Extension Unit, which supplies map data. Premium Audio units take a second update file for it. The long name is from the same Keen Security Lab write-up ([identify](identify.md#what-the-id-means)).
- **Model ID.** The code a unit shows on its Software Update screen, such as `17TDT0NA-EA12`. It gives the tier, and it's the start of the update file's name ([identify](identify.md#read-the-model-id)).
- **Owner portal.** Toyota's website where an owner gets the update file for a car ([updates](updates.md)).
- **Parts No.** The Toyota part number on the unit's Model Information screen, such as `86140-12350` ([identify](identify.md#read-the-model-id)).
- **R-Car E2.** A Renesas processor, part name R8A7794. The Corolla's Audio unit probably has one; that's worked out from a lid marking in an FCC filing and from Pioneer's source ([chips](chips.md#which-chip)).
- **SAM ID.** A third value on the Model Information screen. What it is isn't known, and it may be unique to the unit, so leave it out when you share ([identify](identify.md#read-the-model-id)).
- **T-SB.** A Toyota technical service bulletin, numbered like T-SB-0071-20. The ones read here are on NHTSA's site ([sources](sources.md#bulletins)).
- **TIS.** Toyota's service site, which the bulletins name. Only its login page was reached ([sources](sources.md#toyota-pages)).
- **Touch 2.** Toyota's name for its head units in Europe, after Touch & Go. Whether it shares anything with Entune 3.0 isn't known ([related](related.md#toyota-head-units)).
- **XOR scramble.** A simple way to hide data: each byte is combined with a byte from a short key that repeats. It isn't real encryption. The navigation update file is scrambled this way, worked out from the file itself ([updates](updates.md#its-payload-is-a-repeating-key-xor)).
- **Yocto Project.** A set of open source tools for building a custom Linux system for a device. Pioneer's published source for these units is a Yocto build ([software](software.md#pioneers-source-release)).
