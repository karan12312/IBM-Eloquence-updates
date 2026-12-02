# IBM Eloquence for Android — Official Release & Updates Repository

Official distribution repository and OTA update manifest host for **IBM Eloquence TTS for Android**.

---

## 🚀 Latest Release: v1.0.381 (Build 382)

* **Release Date:** December 2, 2026
* **Package Name:** `com.karan.eloquence`
* **Direct Download:** [IBM Eloquence_1.0.381.apk](https://github.com/karan12312/IBM-Eloquence-updates/raw/main/IBM%20Eloquence_1.0.381.apk)
* **File Size:** 52.01 MB (54,531,819 bytes)
* **SHA-256 Checksum:** `7881271ed66a9ffe73cca507d7c65d79caec3dad5dbd4ee7dca043538c9e9e7e`

---

## 📋 What's New in v1.0.381

### 1. Full Stop Pause Fix (Punctuation None / Off)
* **No Unwanted "Dot" Speech:** Full stops after silenced quotes, brackets, symbols, or emojis—as well as spaced/padded divider periods and isolated `.` tokens when Auto Language Switch splits text—now stay silent and preserve natural pauses instead of being spoken aloud.
* **Decimals, Ellipses & Character Navigation Preserved:** Leading/standard decimals, ellipses, and single-character `.` exploration remain intact.

### 2. Plus Sign Preservation (`File Manager +`, `C++`)
* **Semantic Plus Spoken at None/Off:** Meaningful `+` signs (including trailing or attached `+` like `File Manager +` / `File Manager+`, `C++`, fullwidth `＋`, and `➕`) are preserved so Eloquence speaks `"plus"` even with punctuation set to None or Off, while keeping inline arithmetic and `+` phone prefixes unchanged.

### 3. Standalone Quote Silencing
* **Clean Quoted Names & Filenames:** Delimiter quotes around words or filenames (such as `Deleting 'photo.jpg'`) are silenced before reaching the Eloquence engine under None, Off, and Some punctuation levels, while word-internal apostrophes (`don't`, `It’s`) remain natural.

---

## 📲 How to Install / Update

1. Download [`IBM Eloquence_1.0.381.apk`](https://github.com/karan12312/IBM-Eloquence-updates/raw/main/IBM%20Eloquence_1.0.381.apk).
2. Open the APK on your Android device and confirm installation.
3. If updating from within the app, navigate to **Settings > Check for Updates** to trigger the built-in OTA updater.

---

## 🔒 Verification & Integrity

Verify the integrity of your downloaded APK using SHA-256:

```bash
# Linux / macOS
sha256sum "IBM Eloquence_1.0.381.apk"

# Windows PowerShell
Get-FileHash -Path "IBM Eloquence_1.0.381.apk" -Algorithm SHA256
```

Expected hash:
`7881271ed66a9ffe73cca507d7c65d79caec3dad5dbd4ee7dca043538c9e9e7e`
