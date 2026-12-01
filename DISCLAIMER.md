# Disclaimer

These are a hobbyist's notes. They might be wrong, they aren't legal advice, and what you do to your own car is up to you.

## Not Toyota, not Pioneer

I'm not affiliated with Toyota, Pioneer or any other company named here. None of them asked for this, helped with it or looked it over. Their names and trademarks belong to them, and they're only here because that's what the notes are about.

## It might be wrong

Every claim has a source, and the notes say what was checked and what wasn't. Sources can still be wrong, pages change or disappear, and reading a photo or a file can go wrong. Take each note as what was found on the date it gives, not as true for every car.

What's true for one unit may not be true for yours. Check your own unit's Model ID ([identify](docs/identify.md)) before you act on anything here. One update file the owner portal gave for a Corolla's VIN carried a Camry's Model ID ([updates](docs/updates.md)).

## Not legal advice

[rights](docs/rights.md) quotes the licences and the US law on digital locks, but nobody with legal training has checked it, and it covers US rules only. If it matters, ask a lawyer.

## Your car, your risk

Updating, opening or changing a head unit can stop it working, and it may matter for your warranty or Toyota's terms. Toyota's bulletins say that not following the steps as written "may cause damage to the head unit" ([updates](docs/updates.md#warnings-in-the-bulletins)). Read those warnings first, and don't fiddle with the head unit while you're driving.

## What's in here and what isn't

- No firmware, no update files and no Toyota code. From the update files, [updates](docs/updates.md) prints the readable header fields (Model IDs, versions, part names, sizes, release notes, offsets and the raw bytes of a few header numbers), the first two bytes of one payload and the magic words of two containers, a few file and voice names and one certificate's subject from the readable voice data, SHA-256 hashes for eight of the ten files, and measurements of the parts that can't be read. Beyond those two bytes, it prints none of the unreadable or scrambled contents.
- No keys. The scrambling on the navigation unit's update file was undone to test it, and [updates](docs/updates.md#its-payload-is-a-repeating-key-xor) says how, but the value that undoes it isn't printed. What sits under it isn't identified (it may be KIWI map data), and none of that file is in here.
- Quotes from bulletins, manuals and datasheets are short and link back to where they came from. The chip manuals themselves aren't in here.
- Links to other people's projects are only links. This repo doesn't vouch for them or for what they do.
- No VINs, and none are wanted. See [Help](README.md#help).

## Licence

The write-up is [GPL-3.0](LICENSE). As its sections 15 and 16 say, it comes with no warranty as far as the law allows, and unless the law requires otherwise, nobody who wrote or shares it is liable for damages from using it.
