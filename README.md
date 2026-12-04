# IBM Eloquence for Android — Official Release & Updates Repository

Official distribution repository and OTA update manifest host for **IBM Eloquence TTS for Android**.

---

## 🚀 Latest Release: v1.0.382 (Build 383)

* **Release Date:** December 4, 2026
* **Package Name:** `com.karan.eloquence`
* **Direct Download:** [IBM Eloquence_1.0.382.apk](https://github.com/karan12312/IBM-Eloquence-updates/raw/main/IBM%20Eloquence_1.0.382.apk)
* **File Size:** 52.01 MB (54,531,819 bytes)
* **SHA-256 Checksum:** `0d75ea7749b4e14c09c583c209a59ba4d11a5e370d887dfd16f23cbb1566989d`

---

## 📋 What's New in v1.0.382

### 1. Interruption & Stop-Cancellation Race Fix
* **Clean Cancellation Classification:** When TalkBack or Android's `TextToSpeechService` stops its `SynthesisCallback` before `onStop()` reaches our Binder thread, the request is now classified as `STOPPED` rather than `ERROR`.
* **Idempotent Native Stop Handling:** Deduplicated `EvvEngine.stop()` calls across `onStop()`, the synthesis pump loop, and cleanup paths so interrupted utterances trigger a single native stop.

### 2. Secondary TTS Warmup & Startup Stability
* **Isolated Warmup Latches & Accurate Logs:** `SecondaryTtsPool.stop()` no longer cancels background profile warmup latches during primary speech interruptions, and `"voice data pre-warmed into RAM"` is only logged when a valid WAV warmup completes.
* **Sequential Per-Engine Warmup & Single-Init Guards:** Profiles sharing the same secondary TTS engine warm sequentially rather than racing on a single timeout, and duplicate startup warmups and OTA heartbeat schedules between `Application.onCreate()` and `EvvTtsService.onCreate()` are eliminated.

### 3. Per-Utterance Overhead & Playback Cushioning
* **Voice/Volume Caching & Empty-Request Fast Path:** Cached the active voice shape and volume percent in `EvvEngine` and short-circuited blank flush requests before engine reconfiguration, cutting redundant JNI calls.
* **Underrun Cushioning:** Raised `AudioSink.MIN_LEAD_MS` from 60 ms to 85 ms to provide a full slice of buffer margin at 48 kHz.

---

## 📲 How to Install / Update

1. Download [`IBM Eloquence_1.0.382.apk`](https://github.com/karan12312/IBM-Eloquence-updates/raw/main/IBM%20Eloquence_1.0.382.apk).
2. Open the APK on your Android device and confirm installation.
3. If updating from within the app, navigate to **Settings > Check for Updates** to trigger the built-in OTA updater.

---

## 🔒 Verification & Integrity

Verify the integrity of your downloaded APK using SHA-256:

```bash
# Linux / macOS
sha256sum "IBM Eloquence_1.0.382.apk"

# Windows PowerShell
Get-FileHash -Path "IBM Eloquence_1.0.382.apk" -Algorithm SHA256
```

Expected hash:
`0d75ea7749b4e14c09c583c209a59ba4d11a5e370d887dfd16f23cbb1566989d`
