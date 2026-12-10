# MADDY AppLock (Kotlin, native Android, minSdk 33)

## Build the APK (Android Studio)
1. Install Android Studio (Hedgehog or newer) with JDK 17 and Android SDK 34.
2. File > Open > select the `MaddyAppLock` folder. Let Gradle sync (needs internet once).
3. Build > Build APK(s). Debug APK: `app/build/outputs/apk/debug/app-debug.apk`.
   Command line: `gradle assembleDebug` or `gradle assembleRelease` (release is signed with the debug key for personal use).
4. Copy the APK to the phone, open it, allow "Install unknown apps" for your file manager.

## First-run setup on the Moto E13
1. Create a 4-6 digit PIN, then set a recovery question.
2. Tap "Open Accessibility settings" > Installed apps > MADDY AppLock > On.
   If it is greyed out (Android 13 sideload rule): Settings > Apps > MADDY AppLock > ⋮ > **Allow restricted settings**, then retry.
3. Pick apps to protect. Lock **Settings** too so nobody can switch the service off.
4. Optional: pattern, fingerprint (only offered when the hardware and an enrolled fingerprint exist), notification hiding.

## Per-app lock choice
Tap an app's row in the list: **Common lock** (your main PIN/pattern/fingerprint), **Custom PIN** or **Custom pattern** for that app only.
Example: common lock for everything, a separate PIN for Instagram. Custom PIN must differ from the main PIN. Fingerprint is not offered for custom-locked apps (it would bypass the separate lock). If you forget an app's custom lock, "Forgot PIN?" (recovery question or phone screen lock) removes that custom lock without unlocking the app; it then uses the common lock.

## Hidden Folder
Open it from the **Hidden Folder** button on the main screen (always asks for PIN / pattern / fingerprint), or optionally from the dialer.
- Multiple folders: create, rename, delete. Import: Photos & videos via the Android photo picker (no storage permission), documents/other files via the file picker. Multi-select everywhere. Move files between folders, export, delete.
- Photos open with pinch-zoom and swipe; videos play in-app. Videos are decrypted on the fly (no plaintext file is ever written).
- Storage: app-private folder (`files/vault`), never scanned by Gallery. Every file gets its own AES-256 key, encrypted in 64 KB AES-GCM chunks; the per-file keys and the folder/file index are sealed with the Android Keystore key. Thumbnails are encrypted too.
- Import safety: the original is only read. After encrypting, MADDY decrypts the copy and compares SHA-256 with the original before it counts as imported. Then you are asked whether to delete the originals (default: keep). Android may refuse to delete some originals; MADDY says so and you delete them in Gallery.
- Export: photos -> Pictures/MADDY Export, videos -> Movies/MADDY Export, other files -> Download/MADDY Export (visible to Gallery/Files again), with "remove from Hidden Folder" or "keep a copy".
- Documents cannot be previewed in-app; export them to open them.
- Secret dialer code (Settings > Hidden Folder, off by default): `*#*#62339#*#*`. No call/USSD is made. Android 13 may not deliver secret codes to third-party apps from every dialer, and blocks background activity launches, so MADDY also posts a "Tap to continue" notification. If neither works, use the in-app button.
- Forgotten PIN: the Hidden Folder uses the same PIN as AppLock, so recovery is the same. If the Android Keystore key is ever lost (e.g. factory reset), hidden files cannot be decrypted.

## Dynamic Island (no "Display over other apps" permission)
Drawn as an *accessibility overlay* by the Accessibility service you already enable, so no overlay permission is needed. Open **Dynamic Island** on the main screen.
Live sources: calls (answer / decline through the dialer's own notification buttons), music (play/pause/next, progress), message previews (locked apps only show "New notification"), charging/unplugged/low battery, built-in timer (1-30 min, vibrates and rings at the end), AppLock / Hidden Folder events (locked, unlocked, wrong PIN). Calls, music and previews need Notification access; the rest does not.
Limits: not shown over the keyguard / secure full-screen windows; the timer fires while the phone is awake (no exact-alarm permission is requested); call buttons depend on the dialer's notification.

## Lock screen look
PIN entry (apps, Hidden Folder, setup) uses round translucent keys and dot indicators on a dark gradient.

## Permissions
| Permission | Why |
|---|---|
| Accessibility service | Detect which app opens (window-change events only; screen content is NOT readable: canRetrieveWindowContent=false) |
| USE_BIOMETRIC | Fingerprint via BiometricPrompt |
| POST_NOTIFICATIONS | Optional: hide-notification feature and the dialer-code "tap to continue" notification |
| VIBRATE | Island timer end (normal permission) |
| Notification access (optional) | Same feature |
No INTERNET permission. No QUERY_ALL_PACKAGES (uses a launcher-intent `<queries>`).

## Security design
- PIN / pattern / recovery answer: PBKDF2-SHA256 + random salt, then AES-256-GCM sealed with a non-exportable Android Keystore key. Backups disabled.
- 5 wrong tries => 30 s lockout, doubling up to 10 min.
- Recovery: security question, or the phone's screen lock (BiometricPrompt DEVICE_CREDENTIAL). Anyone who knows your phone's screen lock can therefore reset MADDY's PIN.
- Lock screen and MADDY screens use FLAG_SECURE (no screenshots / recents thumbnails).

## Limits (honest)
- Not protection against system-level bypass: ADB, safe mode, factory reset, rooted devices, or someone disabling the accessibility service via un-locked Settings.
- There can be a split-second flash of the protected app before the lock screen covers it (inherent to accessibility-based lockers).
- Reboots: Android restarts an enabled accessibility service by itself. Some OEMs can still kill it after "force stop"; re-enable it in Accessibility settings.

## Test checklist (do this on the device)
1. Lock WhatsApp, open it -> lock screen; correct PIN -> returns to WhatsApp; wrong PIN -> shake + counter.
2. Relock delay "Immediately": leave and reopen -> asks again. "After 1 minute": reopen within 1 min -> no prompt.
3. Screen off/on with "Lock when screen turns off" -> asks again.
4. Reboot, wait ~1 min, open a locked app -> asks (service auto-restarts).
5. Install a new app -> appears in list on return to MADDY; with "Lock new apps automatically" it is locked.
6. Fingerprint row shows the correct availability for the E13.
7. Forgot PIN -> recovery question / screen lock -> new PIN.
8. Set a custom PIN on Instagram: Instagram needs it, other apps still use the common PIN, the common PIN does not open Instagram.
9. Hidden Folder: create folder, import 2 photos + 1 video + 1 PDF, open photo, play video, export, confirm they appear in Gallery/Files, delete. Confirm hidden photos are NOT in Gallery while hidden.
10. Dynamic Island: Accessibility ON, enable island, press Test island, play music, plug in charger, start a 1 min timer, lock/unlock an app. Call yourself from another phone to test Answer/Decline.
11. Back/Home on the lock screen never reveals the protected app.


## Build APK without a PC (GitHub Actions)
1. Create a GitHub repository and upload the contents of this project (the `MaddyAppLock` folder contents) to its root, including `.github/workflows/build-apk.yml`.
2. Open the repository's Actions tab and select `Build MADDY AppLock APK`.
3. Run workflow (or push to `main`/`master`) and wait for it to finish.
4. Open the completed run and download the `MADDY-AppLock-debug-APK` artifact. Extract the ZIP to get `app-debug.apk`, then install it on the phone.

This workflow builds a debug APK. The project currently declares minSdk 33 (Android 13), so devices below Android 13 cannot install it.
