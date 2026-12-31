# Prayer times and alerts

Ruh calculates prayer times on the phone with the city coordinates in Settings. Default method is Muslim World League, with standard Asr.

You can change the method to North America (ISNA), Umm al-Qura, Egyptian, Karachi, or Dubai. Asr can be Standard or Hanafi.

I still want you to check the times against your local mosque. Calculation methods differ, and a listed city is not the same as standing in your street.

## Alerts

Alerts start off. In Settings you can enable Fajr, Dhuhr, Asr, Maghrib, and Isha one at a time. Sound can be silent or vibrate, a chime, or the adhan. There is a preview button, and a test alert that fires in 30 seconds.

Ruh schedules seven days ahead. Android may fall back to inexact alarms if precise alarm access is off. Settings will say so, and there is a button to allow precise alerts.

Reopen the app at least weekly. After a reboot, Android can restore scheduled alerts, but the seven-day window still needs the app opened again later.

Exploring Islam suspends these alerts.

## Widget

The Android widget shows the next prayer from a cached queue. It asks for a refresh about every 30 minutes. If the queue is stale, open the app.

iOS WidgetKit source is in `ios/RuhPrayerWidget`. It still needs an Xcode widget target, the App Group `group.com.ruh.app`, and a test on a real phone. I have not finished that.

## What I do not claim

Ruh is not a muezzin and not a fatwa. If the phone is in battery saver, an alert can arrive late. If the times look wrong, send me the city, method, Asr setting, and the mosque time you expected.
