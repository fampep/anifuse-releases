# AniFuse — Release Builds

Public, signed release builds for **AniFuse**, a quiet, AniList-native Android
anime app.

> **This repository hosts builds only.** The application source code is private.
> Everything here is produced automatically by the release pipeline and is safe
> to download and install.

## What you'll find here

- **Signed release APKs** — each release is a numbered dev build (`1.2.21b39`)
  or a stable cut (`1.2.21`).
- **A VirusTotal scan link** — every APK is uploaded to VirusTotal during the
  release, and the results permalink is in the release notes so you can verify
  the file before you install it.
- **Release notes** — a clean changelog of what changed between builds.

## Install

1. Open the [latest release](../../releases/latest).
2. Download the `AniFuse_*.apk` asset.
3. Open the file and allow installation from your browser/file manager when
   Android asks.

AniFuse requires **Android 8.0+**. The rolling `dev` tag always points at the
newest development build.

## Verify before you install

Each release notes section links to its **VirusTotal** scan:

- The link opens the file's detection report (`/gui/file/<sha256>/detection`).
- You can confirm the SHA-256 of the APK you downloaded matches the value in
  the release.

Do not install an `AniFuse_*.apk` from anywhere other than this repository or
[anikitty.moe](https://anikitty.moe).

## Disclaimer

AniFuse is unofficial and is not affiliated with AniList, any studio, or any
streaming site. It hosts no video — a stream plays only when an extension
returns a URL, and the app does not control that site. You are responsible for
the laws where you are, and for the terms of every site an extension opens.

No warranty. Use at your own risk.
