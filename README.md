# Fav Chat — Mobile App Releases

Public distribution repository for **Fav Chat** native mobile builds (**Android APK** and **iOS IPA**).

> **Single Permanent Download File:** Fav Chat shares **one single permanent download link** for the native Android app. On every new release build, **`favchat-latest.apk`** is automatically replaced/updated under the `Latest` release so this exact same link always serves the newest signed version — no need to update bookmarks, shared links, or app settings.

---

## Single Shared Download Link (Always Latest Build)

**Direct Android APK Download Link (Shared Inside the App & With Users):**
```
https://github.com/avijit-samanta/FavChat-Releases/releases/latest/download/favchat-latest.apk
```

| Platform | Single Asset File (Replaced Every Build) | Permanent Shared Link |
| :--- | :--- | :--- |
| **Android (Signed APK)** | `favchat-latest.apk` | [Download Latest Android APK](https://github.com/avijit-samanta/FavChat-Releases/releases/latest/download/favchat-latest.apk) |
| **All Releases & Version History** | `v<a.b.cc>` | [Browse All Releases](https://github.com/avijit-samanta/FavChat-Releases/releases) |

---

## How Automatic Native Builds Work Here

- This repository hosts **release binaries only** (application source code is maintained privately in `avijit-samanta/FavChat`).
- You will **not** see `.apk` or `.ipa` files in the **Code** file list above — GitHub binary assets are intentionally kept out of git commit history.
- Every new build is published automatically under **[Releases](https://github.com/avijit-samanta/FavChat-Releases/releases) → `Latest` → Assets**:
  1. **`favchat-latest.apk`** — Signed Android release APK built and uploaded automatically by `npm run release:apk`. Each new build replaces/updates the `Latest` `favchat-latest.apk` asset behind the single shared link above.
  2. **`favchat-latest.ipa`** — iOS build package (attached automatically when iOS cloud builds are published, or distributed via TestFlight once Apple Developer signing is enabled).

---

## How to Install & Update on Android

1. Tap **[Download Latest Android APK](https://github.com/avijit-samanta/FavChat-Releases/releases/latest/download/favchat-latest.apk)** on your Android phone (no GitHub sign-in required).
2. Open the downloaded `favchat-latest.apk` file.
3. If prompted by Android, allow **Install unknown apps** for your browser or file manager, then tap **Install**.
4. **Automatic Update Checks:** Installed Fav Chat apps check this repository automatically on startup and show an **Update available** banner whenever a newer `v<a.b.cc>` build replaces `favchat-latest.apk`. Because every release uses the same signing key, new builds install directly over your existing app without losing local settings.
