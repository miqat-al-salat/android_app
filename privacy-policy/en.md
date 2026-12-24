
# Miqat al-Salat Privacy Policy

**Last updated: 23 December 2026**

This policy explains how the Miqat al-Salat Android application ("the app") handles information.

**Miqat al-Salat does not operate its own servers to collect, store or share your personal data.** Your settings, reading progress, fasting records and other app data are stored locally on your device.

There are a few important exceptions and distinctions:
- When you use your current location, Android's Geocoder service may process your coordinates through an external service to obtain a readable place name.
- Android system backups may include app data if you have enabled device backups.
- Files you export or share are handled by the destination you select.

This policy explains these situations and how your information is handled.

**Application:** Miqat al-Salat  
**Android package:** `com.miqatalsalat.app`  
**Developer:** Mounir BENHAJJAJ  
**Contact:** miqatalsalat@gmail.com

## 1. What the app does

Miqat al-Salat provides prayer times, Qibla direction, remembrance texts (dhikr), a prayer-bead counter, the Quran with translations, an Islamic calendar and fasting records.

Prayer times and the Qibla direction are calculated locally on your device using your selected location and calculation settings.

The app does not require an account or registration.

## 2. Information the app uses

The following table explains what information the app uses, why it is needed and how it is handled.

| Information | Why it is used | How it is handled |
|---|---|---|
| **Your location** (approximate or precise), only when you choose "Use my current location" | To calculate prayer times and the Qibla for your location | Used by the app on your device. Your selected city or location is saved in the app's private storage. It is not sent to the developer. |
| **A place name**, when you use your current location | To display a readable place name instead of coordinates | Android's Geocoder service may process the coordinates through an external service to obtain a place name. This is handled by the Android system service, not by a server operated by the app developer. |
| **Your settings**, including calculation method, language, theme, time format, prayer-time adjustments and notification options | To remember your preferences | Stored locally on your device. |
| **Your progress**, including dhikr progress, tasbih counts and phrases, Quran reading position, read marks, bookmarks and reading plan | To preserve your progress and support reminders | Stored locally on your device. |
| **Your fasting log**, including days marked as fasted, not fasted or made up, and the number of days you need to make up | To track your fasting records | Stored locally on your device. |
| **An audio file you choose**, optionally, for prayer alerts | To play your own alert sound | A copy is stored in the app's private storage. It is not sent to the developer or an app server. You can remove it in Settings. |
| **Backup files** you export or restore | To preserve your information or move it to another device | Files are written to or read from the location you select using Android's file chooser. The app does not send these files to the developer. |
| **Notification and alarm settings** | To schedule prayer alerts and reminders, including after a device restart | Managed locally through Android's notification and alarm systems. |
| **Do Not Disturb access**, optionally, when you enable Friday silent mode | To silence your phone and restore its previous sound behavior afterwards | Used locally on your device. The app does not read your notifications. |

The app does not ask for or use your name, email address, phone number, contacts, microphone, camera, calendar, advertising ID or user accounts.

The app has:
- No sign-in or registration.
- No advertisements.
- No analytics.
- No crash-reporting service.
- No third-party tracking code.
- No Android `INTERNET` permission.

The absence of the Android `INTERNET` permission means the app itself cannot make ordinary internet connections to send your information to its own servers. However, Android system services may perform their own network operations, as explained in this policy.

## 3. Location

Location access is optional.

You can select a city manually and use the app without granting location permission.

If you choose **"Use my current location"**, Android provides an approximate or precise location depending on the permission you grant and your device settings. The app uses this location to calculate prayer times and the Qibla.

The app requests your position when you explicitly choose to use your current location. It does not request continuous background location updates.

You can revoke location permission at any time through your phone's settings. The previously selected place remains saved in the app until you choose another location or clear the app's data.

### Android Geocoder service

To display a readable place name instead of coordinates, the app may use Android's Geocoder service.

Geocoder is an Android system service whose implementation depends on the device. It may contact an external service to resolve coordinates into a place name.

This request is handled by the Android system service rather than by a server operated by the app developer. Its processing is subject to the applicable privacy practices of the device manufacturer or Geocoder service provider.

The app requests a place name once for each of its three supported languages and stores the result locally. This allows the app to reuse the name when you change the language. If a place name cannot be found, the app displays the coordinates and may try again when it starts.

## 4. Sharing and external services

The developer does not sell, rent or share your personal app data with third parties.

The app does not operate an external server that receives your settings, location history, Quran progress, fasting records or other personal app data.

However, certain actions and system services may involve other providers:

- **Android Geocoder:** May process your coordinates when you request a readable place name.
- **Android device backups:** May include app data if you have enabled system backups.
- **Exported or shared files:** Are handled by the storage location, application or recipient you choose.
- **External websites:** If you open a web address from the app, your browser connects to that website, which has its own privacy policy.

These services are not operated by the Miqat al-Salat developer. Their handling of information is governed by their respective privacy policies and settings.

## 5. Where your data is stored and how to delete it

The app stores its settings and personal records in its private storage on your device.

Android may include app-private data in your device backup, for example, if you have enabled backups associated with your Google account. The availability and handling of these backups depend on your Android version, device configuration and backup settings.

You can delete the app's local data by using your phone's settings:

**Settings → Apps → Miqat al-Salat → Storage → Clear data**

You can also uninstall the app.

Clearing app data or uninstalling the app removes its local data, but does not necessarily delete:
- Copies already included in Android device backups.
- Backup files you previously exported.
- Copies of files stored or shared through other applications or services.

These copies must be managed separately through the relevant system, storage or service settings.

Because the developer does not maintain a server-side copy of your app data, there is no developer-held copy to delete.

## 6. Content from other sources

The app includes Quran text, translations published by QuranEnc.com and the Scheherazade New font from SIL Global.

The English Quran translation is by Noor International Center, and the French translation is by Rachid Maach.

This content is bundled with the application and stored on your device.

The app's **"Sources and licenses"** screen lists the individual sources and their applicable versions and licences.

If you open an external website from the app, your phone's browser accesses that website. Its own privacy policy applies to that visit.

## 7. Children

Miqat al-Salat is a general-audience application and is not specifically directed at children.

The app does not require an account or ask users to provide personal profile information. Its handling of location and other information is described in this policy.

## 8. Security

App data is stored in the application's private storage on your device.

Its security also depends on your device's protection, including:
- Your screen lock and device access settings.
- Operating-system and security updates.
- Your device backup configuration.
- The physical security of your device.

The app does not operate a server that receives your personal app data. However, no method of electronic storage or data handling can guarantee absolute security.

You should protect your device and any backup files you export.

## 9. Your privacy rights

The developer does not maintain a server-side database containing your personal app data.

You can manage your locally stored information by changing your app settings, clearing app data or uninstalling the application.

Information handled by Android system services, device backups, external websites or other applications is subject to the relevant provider's privacy policy and controls.

If you have questions about this policy or how the app handles information, contact:

**Mounir BENHAJJAJ**  
**Email:** miqatalsalat@gmail.com

## 10. Changes to this policy

This policy may be updated if the app's features, permissions or information-handling practices change.

If a new feature introduces data processing that affects this policy, the policy will be updated to explain the change. The date at the beginning of the document will also be revised.

The latest version of this policy should be made available through the app's official privacy-policy page.
