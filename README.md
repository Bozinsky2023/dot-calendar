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
To build locally you need JDK 17, the Android SDK and Gradle 8.13: `gradle assembleRelease`.

Every GitHub build has the same signature, so a new version installs over the old one. The signing key
is not in the repository: the workflow reads it from the `SIGNING_KEY` secret, a PKCS12 file encoded in
Base64. Local builds use the debug key of the PC, so they do not install over the GitHub ones.

The font is [Doto](https://github.com/oliverlalan/Doto), under the SIL Open Font License
(`licenses/Doto-OFL.txt`).
