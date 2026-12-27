# Dot calendar

Simple calendar app with nothingos style.

Home screen widget for Android 12 or later, in the style of Nothing OS: the month and the next events.
It reads the phone calendar, which Android syncs with Hotmail and the other accounts. It never changes
the calendar and has no network permission.

1. Add the Hotmail account in the phone settings and turn on calendar sync. The events must be
   visible in the phone calendar app.
2. Install the APK and open the app.
3. Allow the calendar, check that the Hotmail calendar is in the list and tap **Add the widget**.

The widget shows every calendar turned on in the calendar app, and refreshes when one changes and at
midnight. Tapping a day or an event opens the calendar app at that time: Outlook cannot open a single
event from another app. Resize it down to 2x2 for today and the next event only.

## Building

GitHub Actions builds the APK on every push: **Actions** > latest run > **Artifacts**.
To build locally you need JDK 17, the Android SDK and Gradle 8.13: `gradle assembleDebug`.

To install new versions over the old ones, save a PKCS12 key encoded in Base64, with the password
`android`, as the `SIGNING_KEY` secret. Without it every GitHub build has a different signature.

The font is [Doto](https://github.com/oliverlalan/Doto), under the SIL Open Font License
(`licenses/Doto-OFL.txt`).
