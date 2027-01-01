# Install the Android beta

Download [Ruh-0.1.7.apk](https://github.com/sirusmonkey/RUH/releases/download/v0.1.7/Ruh-0.1.7.apk) on Android 7.0 or newer. Open the file and allow the install if the phone asks.

For a smaller download on 64-bit ARM phones, use [Ruh-0.1.7-arm64.apk](https://github.com/sirusmonkey/RUH/releases/download/v0.1.7/Ruh-0.1.7-arm64.apk). Choose the standard APK above if you are unsure.

Open **Settings → App language** to download your language. You only need the APK to get started. The packs are drafts, and some lines can still appear in English. [Languages](Languages.md) has the longer note.

## SHA-256 checksums

```
8bed12f7d4947366f698f389cbde6a24d7c3c288011b2323cd3733b135f0b453  Ruh-0.1.7-arm64.apk
d810edc1bab97be689540363453483aeffd8da92d96752c1fad6bbe3937c1850  Ruh-0.1.7.apk
```

The source archives on that release are documentation only. They are not a second APK.

## First open

Onboarding asks for a mode. Exploring Islam then asks for a reading topic. The other modes ask for a city, because prayer times and qibla are calculated on the device from that city. Ruh does not ask for GPS.

Supported cities right now: Eaglehawk, Melbourne, Sydney, Perth, London, New York, Toronto, Makkah, Dubai, Kuala Lumpur, Karachi, Jakarta, Cairo.

Keep the phone on that city's time zone. I have not built a city search, so if your town is missing you will have to pick the nearest listed city and check the times against your mosque.

## After install

Alerts start off. Turn them on one prayer at a time in Settings if you want them. Reopen the app at least weekly so the seven-day schedule renews.

The Android home widget is optional. Long-press the home screen, add the Ruh widget, and it will read the cached prayer queue.

## Signature warning

This beta uses a development signing key. A later store build may need a fresh install, and that deletes local data. I would rather say that plainly than pretend the beta is a finished store app.

iPhone is not in this beta. iOS support is still in development.
