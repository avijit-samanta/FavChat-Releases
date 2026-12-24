# Fav Chat — Mobile App Releases

Public distribution repository for **Fav Chat** native mobile builds (**Android APK** and **iOS IPA**).

> **Note:** This repository hosts **release binaries only** (application source code is maintained privately). You will **not** see `.apk` or `.ipa` files in the **Code** file list above — all native builds are automatically published under **Releases → Assets**.

---

## Direct Download (Always Latest)

| Platform | File Name | Direct Download / Page |
| :--- | :--- | :--- |
| **Android (Signed APK)** | `favchat-latest.apk` | [Download Latest Android APK](https://github.com/avijit-samanta/FavChat-Releases/releases/latest/download/favchat-latest.apk) |
| **All Releases & Changelogs** | `v<a.b.cc>` | [Browse All Releases](https://github.com/avijit-samanta/FavChat-Releases/releases) |

---

## Where to Find Automatically Built Native Files on GitHub

Every new mobile build is automatically published as a **GitHub Release Asset** (never committed into git history):

1. Open the **[Releases](https://github.com/avijit-samanta/FavChat-Releases/releases)** section (right-hand sidebar of this repository).
2. Open the release tagged **`Latest`** (version tags follow `v<a.b.cc>`, e.g. `v1.2.16`).
3. Expand **Assets** at the bottom of the release notes to find:
   - **`favchat-latest.apk`** — Signed Android release APK built and uploaded automatically by the Fav Chat release pipeline (`npm run release:apk`).
   - **`favchat-latest.ipa`** — iOS package (attached automatically when iOS cloud builds are published, or distributed via TestFlight once Apple Developer signing is enabled).

### Permanent Links (No Update Needed Between Releases)
- **Always download the newest Android APK:**  
  `https://github.com/avijit-samanta/FavChat-Releases/releases/latest/download/favchat-latest.apk`
- **Always open the newest release page:**  
  `https://github.com/avijit-samanta/FavChat-Releases/releases/latest`

---

## How to Install on Android

1. Tap **[Download Latest Android APK](https://github.com/avijit-samanta/FavChat-Releases/releases/latest/download/favchat-latest.apk)** on your Android phone (no GitHub login required).
2. Open the downloaded `favchat-latest.apk` file.
3. If prompted by Android, allow **Install unknown apps** for your browser or file manager, then tap **Install**.
4. **Updating later:** Installed Fav Chat apps check this repository automatically on startup and show an **Update available** banner when a newer `v<a.b.cc>` release is published. Because every release uses the same signing key, new versions install directly over your existing app without losing local settings.
