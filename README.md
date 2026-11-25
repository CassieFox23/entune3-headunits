# entune3-headunits

Notes on Toyota's Entune 3.0 head units in the US (about 2018 to 2021): how to tell which one you have, how they get updated, and what runs inside.

## What this is for

It started with a simple question about a 2020 Corolla: can you get the head unit's software and update it yourself, and what is it running? The answers turned out to be spread across about a dozen Toyota service bulletins on NHTSA's site, Toyota's own pages, a Linux Foundation press release, Wikipedia and a few GitHub projects. This puts them in one place, with a source on every claim.

It's notes, not tools. There's no firmware or Toyota software in here.

## The short version

- **Every unit shows a Model ID.** Menu → Setup → General → Software Update. The first eight characters give the tier: `17TDT0NA` is Audio, `17TDT1NA` Audio Plus, `17TDT2NA` Premium Audio. See [identify](docs/identify.md).
- **All three 2020 Corolla tiers are in Toyota's Pioneer bulletin**, so they're most likely all Pioneer-built. Wikipedia's "Audio Plus and Premium are Panasonic" matches the Camry's bulletins, not the Corolla's.
- **Owners can get updates free, one at a time.** [toyota.com/firmware-updates](https://www.toyota.com/firmware-updates) takes a VIN and gives the update file for that car, if there is one. That file carries the bootloader, kernel and system, but that half looks encrypted; the voice data in it is plain. One file it gave for a 2020 Corolla's VIN carried a 2018 Camry's Model ID. Picking the Model ID on a second try gave the right one, so check yours before installing. See [updates](docs/updates.md).
- **It's meant to be Linux.** Toyota and the Linux Foundation said in 2017 that this generation runs Automotive Grade Linux. Wikipedia says Entune before it ran QNX. But one Pioneer-built Camry unit studied on GitHub runs Android 7.1.2. See [software](docs/software.md).
- **Nobody has cracked it open in public**, as far as a search could find. The closest projects are in [related](docs/related.md).

## What's in here

| Path | What it is |
|---|---|
| [`docs/identify.md`](docs/identify.md) | Reading the Model ID, and the Model ID tables for the Corolla, Corolla Hatchback and 2019 RAV4 |
| [`docs/updates.md`](docs/updates.md) | The owner portal, the dealer route, the steps in the car, the warnings, and what's inside one update file |
| [`docs/software.md`](docs/software.md) | AGL, the Android exception, and open source notices |
| [`docs/related.md`](docs/related.md) | Other projects: Toyota, other brands, and wireless CarPlay dongles |
| [`docs/sources.md`](docs/sources.md) | Every bulletin and page used, with links |

## Open questions

- Do the US units, the Pioneer ones especially, run AGL or Android?
- Is the system half of a `.kwi` update file really encrypted, and is it signed? It looks encrypted, and its voice-data half is plain ([updates](docs/updates.md#inside-one-update-file)).
- Where does Toyota publish the GPL source for these units? The lead is the head unit's own software information screen ([software](docs/software.md#open-source-notices)).
- Which 2020 Corolla trims got which tier? One 2020 Corolla had Audio ([identify](docs/identify.md#seen-on-a-real-unit)); 2021's trims are in [identify](docs/identify.md#2021-corolla) too.
- Are the slides or a video from the 2019 "Tuning Entune" talk online?

## Toyota

I'm not affiliated with Toyota at all. Nobody there asked for this, helped with it or looked it over.

Toyota and Entune are Toyota's trademarks. The names are only here because that's what this is about.

There's no Toyota firmware or code in this repo. What's quoted from the bulletins is file names, menu paths and short warnings, each linked back to the bulletin on NHTSA's site. From one update file, only part names, version strings, a release note and a few file names are quoted. No update file is in here.

## Help

Got a question, or spotted something wrong? Open an issue: [github.com/CassieFox23/entune3-headunits/issues](https://github.com/CassieFox23/entune3-headunits/issues)

A Model ID from a car that isn't in the tables is welcome, with the model, year and tier. Leave the VIN out: it isn't needed and it identifies the car.

## License

The write-up is [GPL-3.0](https://www.gnu.org/licenses/gpl-3.0.html). See [`LICENSE`](LICENSE). Holder: Cassie_Fox.
