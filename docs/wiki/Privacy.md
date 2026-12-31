# Privacy

Settings, city, bookmarks, prayer check-ins, saved duas, and dhikr counts stay on the device. Ruh does not ask for GPS. There is no account, advertising, or tracking.

Android backup is off for the app (`allowBackup="false"`), so a phone backup should not quietly copy this local data.

## When the phone does use the network

Optional chapter audio, extra translations, and mosque search contact Islamic Network, jsDelivr, or Masjidbox. In version 0.1.2, Android users can select Settings → Support → Check for updates to read `version.json` from GitHub. The published 0.1.1 build checks automatically on startup after onboarding. Those services see a normal web request, including an IP address.

Opening a map, RSVP, license, or support link leaves the app.

The bundled community directory is sample data. A real directory needs `--dart-define=RUH_HUB_URL=` pointing at your own HTTPS `hub.json`. Masjidbox search needs a developer key typed in for each lookup. Do not put that key in the repo.

## Uninstalling

Uninstalling deletes local bookmarks and prayer history. The beta signing warning matters here: if Android forces a fresh install later, that local data goes with it.
