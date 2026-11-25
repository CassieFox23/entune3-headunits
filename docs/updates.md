# Updates

There are two ways to get Toyota's head unit software: the owner portal, which is free, and the dealer system, which takes a login. Neither gives you a full system image. You get one update file for one head unit.

## The owner portal

[toyota.com/firmware-updates](https://www.toyota.com/firmware-updates), read 24 Nov 2026:

- You type in your VIN, and it shows any update for that car.
- The download goes onto a USB flash drive. Toyota's [download guide](https://www.toyota.com/content/dam/sdp/toyota/assets/ToyotaSDPUserGuide.pdf) says the drive has to be **blank** and **2 GB or larger**.
- It's only for vehicles made for the continental US, Alaska and Hawaii.
- Navigation map updates aren't on it. Toyota sends those to dealers.
- After the download, the site gives the steps for installing it in the car.

Whether a given car has anything waiting only shows up once its VIN is entered.

## The dealer route

Each service bulletin links its update files into Toyota's dealer portal, TIS ([techinfo.toyota.com](https://techinfo.toyota.com)). The links inside the bulletin PDFs look like `/t3Portal/calibration/17TDT0NA-EA62_1010`, which is a TIS path, so the files open only with a TIS login. The bulletins also send you to TIS for the USB drive requirements ("TIS – Diagnostics – Reprogramming – Reference Documents – Multimedia Software Download Instructions"). TIS's current prices and terms haven't been checked for this repo.

## The steps in the car

This is the Pioneer procedure in [T-SB-0071-20 Rev1](sources.md#bulletins), shortened. Follow the one the portal or bulletin gives you for your unit.

1. Start the engine.
2. **Menu** → **Setup** → **General** → **Software Update**.
3. Write down the Model ID and check the version (see [identify](identify.md)).
4. Plug in the USB drive.
5. Check that the new version shows on the Software Update screen, then select **Update Software** → **OK** → **Agree** → **Yes**.
6. The install takes about 10 minutes. Leave the engine on and the drive in.
7. When it says "The software is ready for updating", turn the car off, then back on to finish.
8. Once it's done, pull the drive and check the version again.

The Panasonic bulletin [T-SB-0046-20](sources.md#bulletins) adds a step first: turn **Automatic Update Check** off under Software Update Setting, then restart the car.

## Warnings in the bulletins

- "Failure to follow the procedure exactly as written may cause damage to the head unit." That's [T-SB-0044-20](sources.md#bulletins), the Pioneer "Phase 3" update, which it calls a full reformat. It's the one that added Apple CarPlay and Amazon Alexa to 2018 Camry and Sienna units.
- The same bulletin says every file from the zip has to sit at the **root** of the USB drive, "otherwise damage to the head unit will occur".
- Don't turn the car off or pull the drive while it's updating. T-SB-0044-20 also says to leave the ignition off for **at least 60 seconds** at one point, and that turning it on sooner "may result in damage to the head unit".

## The `.kwi` files

Update files are named `<Model ID>_<version>.kwi`. The versions in the file names line up with the bulletin text: T-SB-0071-20 is for Audio units on version 1009 or earlier, and its Audio files end in `_1010`.

What's inside a `.kwi` file (a plain archive, or signed or encrypted) isn't known here. No public write-up on the format turned up. One GitHub project, [CD-I_ADPCM_audio_codec_KIWI_122](https://github.com/profi-max/CD-I_ADPCM_audio_codec_KIWI_122), plays sound from a `VOICEDAT.KWI` Toyota navigation file. That's navigation data, and it may have nothing to do with these update files.
