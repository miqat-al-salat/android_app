# Miqat al-Salat

[العربية](README.md) · [Français](README-fr.md)

**A complete Islamic companion for Android, designed to work offline.**

Prayer times, Quran, Dhikr, Qibla, fasting and the Islamic calendar — bringing essential Islamic tools together in one application.

[![Google Play](https://img.shields.io/badge/Google_Play-Download-414141?logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=com.miqatalsalat.app)
![Version](https://img.shields.io/badge/version-1.0.13-blue)
![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white)
![Languages](https://img.shields.io/badge/languages-EN%20%7C%20FR%20%7C%20AR-purple)

No account. No advertisements. No analytics. No internet permission.

Your personal data stays on your device, with the exception of operating-system services and actions you explicitly initiate, as explained in the [privacy policy](privacy-policy/en.md).

<p align="center">
  <img src="user-guide/img/home.png" alt="Prayer times home screen" width="190">
  <img src="user-guide/img/calendar.png" alt="Islamic calendar" width="190">
  <img src="user-guide/img/dhikr.png" alt="Dhikr and remembrance" width="190">
  <img src="user-guide/img/quran-page.png" alt="Quran reader" width="190">
</p>

## Download

Miqat al-Salat is available on Google Play.

[**Download Miqat al-Salat on Google Play**](https://play.google.com/store/apps/details?id=com.miqatalsalat.app)

### Compatibility

- Platform: Android
- Minimum Android version: Android 8.0 (API 26)
- Current version: 1.0.13
- Package: `com.miqatalsalat.app`
- Languages: English, French and Arabic

## Features

### Prayer and worship

- **Prayer times:** Fajr, Sunrise, Dhuhr, Asr, Maghrib and Isha, calculated locally using the app's astronomical calculations. Six calculation methods, including the Moroccan Ministry of Habous and Islamic Affairs reference method, standard or Hanafi Asr, elevation, individual prayer-time adjustments and Hijri date correction of up to two days.
- **Qibla:** Compass indicating the direction of the Kaaba.
- **Tasbih:** Traditional 33 / 33 / 33 / 1 bead ring and a customizable counter with your own phrase and target.
- **Dhikr:** Morning, evening, sleep and after-prayer invocations, the 99 Beautiful Names, Ayat al-Kursi and Surah Al-Kahf.

### Quran

- Read by surah, juz or hizb.
- Search by surah name or verse reference (for example, `2:255`).
- Reading progress, stopping point and bookmarks.
- Personal reading plan.
- Share Quran content.
- English and French translations from QuranEnc.

### Islamic calendar and fasting

- Monthly calendar with Gregorian and Hijri dates.
- Islamic occasions and important dates.
- Monthly prayer schedules in Gregorian or Hijri format, shareable as images or PDFs.
- Fasting log for Ramadan, make-up days, Eid, Arafah, Ashura, the White Days and other occasions.
- Optional reminders on the evening before relevant occasions.

### Notifications and reminders

- Prayer-time notifications and advance reminders.
- Persistent prayer notification that stays until confirmed.
- Friday Surah Al-Kahf reminder.
- Custom alert sounds using your own audio file, including optional sound behavior when the phone is silent.
- Optional supplications after each prayer.
- Optional silent mode for Friday prayer.
- Notification health check to identify blocked alerts and explain how to fix them.

### Home-screen and lock-screen features

- Two home-screen widgets.
- Optional display of the day's prayer times on the lock screen.

### Personalization and data management

- English, French and Arabic, including right-to-left Arabic support.
- 13 colour palettes.
- Automatic dark theme.
- Backup and restoration of settings, location, Tasbih counts, Quran progress and fasting records.

## Privacy by design

Miqat al-Salat is designed to keep your personal information on your device.

- No user accounts or registration.
- No advertisements or analytics.
- No crash reporting or third-party tracking code.
- No Android `INTERNET` permission.
- Location is optional and requested only when you choose to use your current location.
- Prayer times and Qibla calculations are performed locally.
- Settings, fasting records, Dhikr and Quran progress are stored in the app's private storage.

**An important technical detail:** When you use your current location, Android's Geocoder service may request a place name from an external service to display a city instead of coordinates. This request is handled by the operating system, not by the app itself.

Android device backups may also include app data if you have enabled system backups.

You can read the complete [Privacy Policy](privacy-policy/en.md) for details.

## Permissions

The application requests Android permissions required for its features.

| Permission | Purpose |
|---|---|
| `ACCESS_COARSE_LOCATION` | Optional approximate location. |
| `ACCESS_FINE_LOCATION` | Optional precise location. |
| `POST_NOTIFICATIONS` | Display prayer reminders and other notifications. |
| `SCHEDULE_EXACT_ALARM` | Schedule notifications at their intended times. |
| `RECEIVE_BOOT_COMPLETED` | Restore scheduled alerts after device restart. |
| `ACCESS_NOTIFICATION_POLICY` | Optional Do Not Disturb functionality for Friday silent mode. |

The application also declares:

- `com.android.vending.CHECK_LICENSE` — Google Play licensing-related permission.
- `com.miqatalsalat.app.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` — Internal permission associated with dynamically registered broadcast receivers.

Some permissions and special accesses require explicit user approval through Android settings.

## Documentation

| Resource | Arabic | French | English |
|---|---|---|---|
| User guide | [العربية](user-guide/ar.md) | [Français](user-guide/fr.md) | [English](user-guide/en.md) |
| Privacy policy | [العربية](privacy-policy/ar.md) | [Français](privacy-policy/fr.md) | [English](privacy-policy/en.md) |

## Prayer-time accuracy and religious guidance

Prayer times are calculated locally using astronomical methods. Results may differ slightly from local mosque schedules or official announcements. Each prayer time can be adjusted individually.

The Moroccan Ministry of Habous and Islamic Affairs reference tables are used to test the calculations; this does not imply official endorsement or certification of the application.

Hijri dates and Islamic occasions may also vary according to local moon-sighting practices.

The application is a practical tool and does not replace guidance from qualified religious authorities.

## Sources and credits

- **Quran text and page layout:** King Fahd Glorious Quran Printing Complex developer platform. The app's *Sources and licenses* screen, accessible from About, lists individual sources and their licences.
- **English Quran translation:** `english_saheeh` from QuranEnc, by Noor International Center.
- **French Quran translation:** `french_rashid` from QuranEnc, by Rachid Maach.
- **Quran translations:** [QuranEnc.com](https://quranenc.com), reproduced unchanged under its applicable terms.
- **Arabic text font:** Scheherazade New, distributed under the SIL Open Font License 1.1.
- **Prayer-time reference:** Moroccan Ministry of Habous and Islamic Affairs reference tables, used for calculation testing.

Third-party content remains subject to its respective licences and attribution requirements.

## Contact and feedback

For questions, suggestions or bug reports, use the **Send feedback** link in the application's About screen.

## Licence

The Miqat al-Salat application source code is proprietary. All rights are reserved by the author.

No open-source licence has been granted for the source code. Third-party materials remain subject to their respective licences, listed above and in the application.