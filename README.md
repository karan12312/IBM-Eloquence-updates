# IBM Eloquence for Android — Official Release & Updates Repository

Official distribution repository and OTA update manifest host for **IBM Eloquence TTS for Android**.

---

## 🚀 Latest Release: v1.0.383 (Build 384)

* **Release Date:** December 5, 2026
* **Package Name:** `com.karan.eloquence`
* **Direct Download:** [IBM Eloquence_1.0.383.apk](https://github.com/karan12312/IBM-Eloquence-updates/raw/main/IBM%20Eloquence_1.0.383.apk)
* **File Size:** 52.01 MB (54,531,819 bytes)
* **SHA-256 Checksum:** `1540aca7c7d62ae56958085e48eb6f0220dc8dad358580849c401d70bd6348d8`

---

## 📋 What's New in v1.0.383

### 1. Framework Callback Stop-Race Fix
* **Stop State Detection:** `AudioRoutingHelper.isCallbackStopped()` and `SafeSynthesisCallback.hasFinished()` now detect Android `PlaybackSynthesisCallback` cancellation (`mStatusCode == STOPPED`) even when `hasFinished()` is still `false` and `onStop()` has not yet reached the Binder thread.
* **Accurate Sink & Cleanup Handling:** Fixed `EvvTtsService.finishSink()` ignoring `sink.finish()` failures, fixed `AudioSink.finish()` for buffered tiny tails, suppressed spurious early-end error logs on callback aborts in `EloquenceRenderer`, and initialized `stopToken` to `-1`.

### 2. DAC Keep-Alive Idle Churn Fix
* **Clean Disabled Lifecycle:** `DacKeepAliveManager` no longer registers `AudioRecordingCallback` or logs keep-alive releases when `dacKeepAlive` is disabled, and only logs active releases when a keep-alive `AudioTrack` exists.

### 3. Diagnostic Telemetry & Context Retention
* **Self-Contained `KEY EVENTS`:** `SYNTH_EXIT ending=ERROR` now logs `stage=...` and `rc=...` (plus `nativeRc` when applicable).
* **Preserved Failure Context:** Raised `AppLogger` in-memory capacity to 20,000 entries with current-session disk recovery in `getLogsSince`, and added bounded in-memory `KEY EVENT CONTEXT` snapshots (60 entries) for errors and stalls in `DiagnosticReport`.

---

## 📲 How to Install / Update

1. Download [`IBM Eloquence_1.0.383.apk`](https://github.com/karan12312/IBM-Eloquence-updates/raw/main/IBM%20Eloquence_1.0.383.apk).
2. Open the APK on your Android device and confirm installation.
3. If updating from within the app, navigate to **Settings > Check for Updates** to trigger the built-in OTA updater.

---

## 🔒 Verification & Integrity

Verify the integrity of your downloaded APK using SHA-256:

```bash
# Linux / macOS
sha256sum "IBM Eloquence_1.0.383.apk"

# Windows PowerShell
Get-FileHash -Path "IBM Eloquence_1.0.383.apk" -Algorithm SHA256
```

Expected hash:
`1540aca7c7d62ae56958085e48eb6f0220dc8dad358580849c401d70bd6348d8`
