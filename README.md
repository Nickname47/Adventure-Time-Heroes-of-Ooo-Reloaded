## Adventure-Time-Heroes-of-Ooo-Reloaded

Tested on: Galaxy S25 Ultra (One UI 8.5, Android 16)
Base file: third-party re-signed APK, app version 1.2.10

# Compatibility
- Removed the 32-bit native library libImmEndpointWarpJ.so
  (armeabi and armeabi-v7a), used for haptic effects.
- Added targetSdkVersion 24 (none was declared). minSdkVersion stays 9.

# Network
- Disabled internet access by renaming the INTERNET permission
  in AndroidManifest.xml to an invalid one (INTERNOT).

# Crash fixes (classes.dex)
- AzaGmg downloader: skips the "more games" download.
- Fyber.start(): no longer starts the Fyber ad module.
- Fyber reporter and video cache service: disabled.
- Fyber interstitial ad requests: disabled.

# Signing
- Removed the old signature and re-signed with a personal key

# Unchanged
- Graphics, audio, levels and gameplay files were not edited.

# Known issues / not verified
- Android shows an "older version of Android" warning; tap OK.
- Other ad and tracking code is still inside the app.
- Haptics, save progress and a full playthrough are not verified.
- The base APK was flagged by 7 of 67 engines on VirusTotal.
