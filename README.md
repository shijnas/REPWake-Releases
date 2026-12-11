# REPWake Releases

Official Android distribution repository for **REPWake — Earn Your Silence**.

## Application Specifications
- **Application Name:** REPWake
- **Package Identifier:** `com.repwake`
- **Version:** `1.0` (`versionCode: 1`)
- **Minimum Android Version:** Android 8.0 Oreo (`minSdk = 26`)
- **Target SDK:** Android 14 (`targetSdk = 34`)
- **Architecture:** Offline-first native Android (Kotlin, Jetpack Compose, CameraX, Google MediaPipe Tasks Vision)
- **Network Permissions:** None (100% on-device processing; `INTERNET` permission removed)

## Installation Instructions
1. Open the latest release under [Releases](https://github.com/shijnas/REPWake-Releases/releases).
2. Download the verified production-signed `REPWake-v1.0-release.apk` asset directly (no GitHub sign-in required).
3. Verify the APK SHA-256 checksum against the release notes.
4. On your Android 8.0+ device, open the downloaded APK and allow app installation from your browser or file manager.
5. Launch **REPWake** and grant **Camera**, **Notifications**, and **Exact Alarm** permissions.

## Release Status
Production APK publishing is awaiting an authorized release signing keystore (`*.jks` / `*.keystore`). Debug-signed build artifacts are intentionally withheld from public distribution to preserve upgrade signature integrity.