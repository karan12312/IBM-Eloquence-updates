# IBM Eloquence for Android — Official Release & Updates Repository

Official distribution repository and OTA update manifest host for **IBM Eloquence TTS for Android**.

---

## 🚀 Latest Release: v1.0.380 (Build 381)

* **Release Date:** December 1, 2026
* **Package Name:** `com.karan.eloquence`
* **Direct Download:** [IBM Eloquence_1.0.380.apk](https://github.com/karan12312/IBM-Eloquence-updates/raw/main/IBM%20Eloquence_1.0.380.apk)
* **File Size:** 52.01 MB (54,531,819 bytes)
* **SHA-256 Checksum:** `f002b707102d7a1ebdb070b9ad5327902025ec60d6ec2839af84926bec5f978c`

---

## 📋 What's New in v1.0.380

### 1. Settings Launch & Backup Restore Crash Fix
* **Self-Healing Preference Reads:** Guarded `SharedPreferences` readers against `ClassCastException` mismatches (such as integer `precise_speed` entries), automatically repairing corrupted preference types back to their expected schema.
* **Typed Precise Speed Backup:** Backup JSON export/import now preserves `precise_speed` as `Float` and `unlock_precise_speed` explicitly across both `core` and legacy `extra_preferences`.

### 2. Multi-Engine, Direct Boot & Gemini Reliability
* **Direct Boot Temp Cache & Engine Sync:** Added device-protected temp cache fallback/cleanup and synchronized secondary TTS binder calls (`SecondaryTtsPool`), plus shutdown-safe prefetch handling in `MixedLanguageRenderer`.
* **Null-Safe Dialogs & Resource Cleanup:** Guarded background `TextToSpeech` voice probes across profile/rule dialogs, removed unsafe non-null assertions in Gemini/auto-switch components, and ensured OkHttp responses and `AudioTrack` resources close cleanly.

### 3. Special Content Voice Routing (`Punctuation Reading Voice`)
* **Configurable Punctuation Routing:** Added Punctuation Reading Voice configuration (**Automatic (Natural Flow)**, Primary Eloquence, or a dedicated language profile) alongside Number Reading Voice for mixed-language speech.

### 4. Complete Crash Diagnostics
* **Full Fatal Stack Capture:** P1 crash reports now capture complete `AndroidRuntime` fatal crash blocks (`FATAL EXCEPTION`, `Caused by:`, and obfuscated frames) belonging to `com.karan.eloquence` while filtering out other apps.

---

## 📲 How to Install / Update

1. Download [`IBM Eloquence_1.0.380.apk`](https://github.com/karan12312/IBM-Eloquence-updates/raw/main/IBM%20Eloquence_1.0.380.apk).
2. Open the APK on your Android device and confirm installation.
3. If updating from within the app, navigate to **Settings > Check for Updates** to trigger the built-in OTA updater.

---

## 🔒 Verification & Integrity

Verify the integrity of your downloaded APK using SHA-256:

```bash
# Linux / macOS
sha256sum "IBM Eloquence_1.0.380.apk"

# Windows PowerShell
Get-FileHash -Path "IBM Eloquence_1.0.380.apk" -Algorithm SHA256
```

Expected hash:
`f002b707102d7a1ebdb070b9ad5327902025ec60d6ec2839af84926bec5f978c`
