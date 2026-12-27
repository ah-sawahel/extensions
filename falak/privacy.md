# Falak Privacy Policy

**Effective date:** 20 October 2026
**Last updated:** 27 December 2026

Falak ("the app", "we", "us") is published by Sawa. Package: com.sawa.falak. This policy explains what the app does with information. The short version: Falak has no accounts and no server of ours. Your location, sensor readings and camera images are used on your device only. The Google and Apple services listed below (ads, purchases and, from version 1.0.4 and only if you allow it, diagnostics) have their own data practices, which we describe as accurately as we can.

## 1. What we do not do

- We do not run a backend and do not receive or store your data on servers we operate.
- There are no accounts, sign-in, or profiles.
- We do not send your location, your saved place, your sensor readings or your camera images to us or to anyone.
- We do not sell your personal information.

## 2. Data table

| Data | Purpose | Shared with | Retention | Your control |
|---|---|---|---|---|
| Approximate location (coarse GPS fix), only if you tap the GPS button and allow the permission | Compute the sky, Moon, Hilal and event times for where you are | Nobody. Used on your device only | Only the chosen place is saved on your device (see next row) | Deny or revoke the Location permission in your phone's settings; choose a city by name instead. The app works fully without GPS |
| Chosen place (a city you pick, or the place found by GPS), saved locally | Remember your place between launches | Nobody. Stays in the app's private storage on your device | Until you change it, clear the app's data, or uninstall | Change it in Settings, or clear app data |
| Motion and orientation sensors | Point-the-phone sky mode and the camera view | Nobody. Read live on your device, not stored or sent | Not retained | Use drag mode instead; leave the sky screen |
| Camera images (camera view, Pro; In your room, iPhone) | Show the stars and planets drawn over the live camera picture, or place the Moon and planets in your room | Nobody. Frames are processed on your device and are not stored or sent | Live frames are not kept. Photos you take with the shutter in the camera view are saved in the app's private storage on your device (the newest 10); photos taken in In your room are not saved by the app | Do not open these views; deny the Camera permission; clear app data |
| App settings (language, night mode, place, Hijri adjustment, reminder and alert choices, onboarding done, ad session count, Pro status cache) | Run the app as you set it up; decide when ads may appear | Nobody. Stored on your device | Until you clear app data or uninstall | Change in Settings, or clear app data |
| Home-screen widget data (Moon phase, Hijri date, times for your place) | Show the widgets you add | Nobody. Prepared by the app and stored on your device for the widget | Until you remove the widget, clear app data or uninstall | Remove the widget |
| Reminders and sky alerts (local notifications) | The monthly Hilal Night reminder and, with Pro, alerts for eclipses, planet events, Moon phases and meteor showers | Nobody. Scheduled on your device by the app; no push server | Until you turn them off or uninstall | Opt-in. Turn them off in Settings or in your phone's notification settings |
| Images you share (Hilal Night card, camera photos) | Let you share a result or a photo | Only the app you pick in the system share sheet, and only when you tap Share. We do not see it | What the receiving app keeps is up to that app | Do not tap Share |
| Advertising data (see section 4: advertising ID, IP address, device and app information, ad interactions) | Show ads in the free version, with your consent where required | Google AdMob | Controlled by Google | Consent choices (Privacy options in Settings, where shown); reset or delete your advertising ID, or refuse tracking on iPhone, in your phone's settings; buy Pro to remove ads |
| Purchase data for Pro (one-time unlock) and optional tips | Process the purchase and let you restore Pro | Google Play on Android, Apple on iPhone | Controlled by Google Play or Apple | Restore Purchases in the app; manage purchases in your store account |
| Diagnostics, from version 1.0.4 and only if you allow it: crash reports and basic usage statistics (see section 5) | Find and fix crashes and learn which features are used | Google (Firebase Crashlytics and Google Analytics for Firebase) | Crash reports: 90 days. Analytics data linked to an app instance: up to 14 months; combined statistics may be kept longer | Off by default. Turn it on or off in Settings (Share crash reports and usage stats) |
| Emails you send to our support address | Reply to you | Us (and our email provider) | As long as needed to handle the request, then deleted | Ask us to delete |

## 3. Permissions the app uses

- **Approximate location:** only when you tap the GPS button. Foreground only, never in the background. If you refuse, pick a city by name.
- **Camera:** only when you open the camera view (Pro) or In your room. Never in the background. If you refuse, the rest of the app works as usual.
- **Notifications (iPhone, and Android 13 and later):** only if you turn on the Hilal Night reminder or sky alerts. On Android the app also uses the "run at startup" and "keep awake" permissions so scheduled reminders survive a restart. The app uses vibration for the on-target signal in the crescent hunt.
- **Internet and network state:** used by the ads and purchase components. The sky, Moon, Hijri date, Hilal and event features work offline.
- **Advertising ID and Android ad services:** the ads component may read your Android advertising ID and use Android's privacy-preserving ad services, subject to your consent and your Android settings.
- **Google Play Billing (Android) or Apple In-App Purchase (iPhone):** used to buy and restore Pro.
- **Tracking permission (iPhone):** from your second session on, before any ad loads, iOS may ask whether Falak can track you across other companies' apps and websites. Ads use Apple's advertising identifier (IDFA) only if you allow it. If you refuse, ads may be less relevant and nothing else in the app changes. Change this anytime in iPhone Settings > Privacy & Security > Tracking.
- **Motion and home-screen widgets (iPhone):** motion data is read live on your device. Widgets read data the app stores on your device through a private App Group.

## 4. Third parties

These services run inside the app and receive data directly from your device. We do not control them. Their policies apply to what they collect.

- **Google AdMob (ads) and Google's User Messaging Platform (consent).** Shows ads in the free version, never on the sky view or the Hilal screens. Where required (for example in the European Economic Area, the UK and similar regions), the app asks for your consent before requesting ads, and uses personalized ads only if you agree. Without that consent, ads may be limited or non-personalized where the law allows. Pro removes ads.
  - How Google uses data from apps that use its services: https://policies.google.com/technologies/partner-sites
  - Google Privacy Policy: https://policies.google.com/privacy
  - Google Mobile Ads SDK data disclosure: https://developers.google.com/admob/android/privacy/play-data-disclosure (Android) and https://developers.google.com/admob/ios/privacy/data-disclosure (iPhone)
  - Manage ad personalization: https://myadcenter.google.com
- **Firebase Crashlytics and Google Analytics for Firebase (diagnostics), from version 1.0.4 and only if you allow it.** See section 5.
  - Privacy and security in Firebase: https://firebase.google.com/support/privacy
  - Google Privacy Policy: https://policies.google.com/privacy
- **Google Play Billing (Pro purchase).** The purchase is handled by Google Play. We receive only the purchase result (whether Pro is unlocked) on your device; we do not see your payment details. https://policies.google.com/privacy and https://play.google.com/about/play-terms/
- **Apple In-App Purchase (Pro purchase on iPhone).** The purchase is handled by Apple. We receive only the purchase result on your device; we do not see your payment details. https://www.apple.com/legal/privacy/

## 5. Diagnostics

Versions before 1.0.4 contain no crash-reporting or analytics component and send no diagnostics.

From version 1.0.4, Falak can share crash reports and basic usage statistics. **It is off by default.** Nothing is collected for diagnostics until you tap Share when the app asks, or turn on "Share crash reports and usage stats" in Settings.

If you allow it:

- **Crash reports (Firebase Crashlytics):** what failed in the app (stack trace and error details), the time, your device model, operating system version, app version, the state of the app at the time, and an identifier for this installation.
- **Usage statistics (Google Analytics for Firebase):** events such as opening a screen, opening Hilal Night, creating or sharing a card, opening an object in the sky (which planet, or just "star"), using the room view, finishing the welcome screens, viewing or closing the Pro screen, making or restoring a purchase, and ad requests and displays, with device and app information and an identifier for this installation. Google may derive an approximate region (such as country or city) from your IP address.

Our events do not include your GPS location, your chosen place, your camera images, your name or your contact details. Diagnostics do not use the advertising identifier, and we use them only to fix problems and improve the app, never for advertising or tracking.

You can turn it off in Settings at any time, and collection stops from then on. Data already sent is handled by Google for the retention periods in section 2.

## 6. Children

Falak is for people aged 13 and over. It is not directed to children under 13 (or under the higher age that applies in your country), and we do not knowingly collect their data. Because we hold no accounts and run no server, we have nothing to delete on our side. If you believe a child has used the app, contact us and we will help; ad and purchase data held by Google is managed through Google.

## 7. Your rights and choices

Because we do not hold your personal data, most choices are on your device: revoke permissions, clear app data, uninstall, reset your advertising ID, change ad consent, turn diagnostics off. If you are in the EEA, the UK or a similar region you may have rights of access, correction, deletion, objection and portability, and the right to complain to your data protection authority. For data held by Google, use Google's tools (https://myaccount.google.com/data-and-privacy). For anything we hold (such as support emails), contact us.

**Legal basis (EEA and UK):** consent for personalized ads and for diagnostics; performance of a contract for processing your purchase (by Google Play or Apple); legitimate interest for replying to your messages.

## 8. Security and transfers

Data stored by the app stays in its private storage on your device. Google's components communicate over encrypted connections. Google may process data in countries other than yours, under its own policies and transfer safeguards.

## 9. Changes

We will update this page when the app's practices change and change the "Last updated" date. Material changes will also be noted in the app's release notes.

## 10. Contact

Publisher: Sawa
Email: ah.sawahel+support@gmail.com
