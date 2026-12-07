# IBM Eloquence for Android — Official Release & Updates Repository

Official distribution repository and OTA update manifest host for **IBM Eloquence TTS for Android**.

---

## 🚀 Latest Release: v1.0.384 (Build 385)

* **Release Date:** December 7, 2026
* **Package Name:** `com.karan.eloquence`
* **Direct Download:** [IBM Eloquence_1.0.384.apk](https://github.com/karan12312/IBM-Eloquence-updates/raw/main/IBM%20Eloquence_1.0.384.apk)
* **File Size:** 52.01 MB (54,531,819 bytes)
* **SHA-256 Checksum:** `24ed3d0afdb9592ed3fbf9db975a34a8a585145ea649f43407166e645d29b20a`

---

## 📋 What's New in v1.0.384

### 1. Secondary Engine Cancellation & Prefetch Fix
* **Clean Interruption Handling:** `SecondaryTtsPool` now catches `InterruptedException` explicitly across `awaitPendingStop()`, `getEngine()`, and `synthesizeOnce()`, returning a cancelled outcome instead of logging false `[ERROR]` traces or cooling down healthy engines when speech is interrupted.
* **Request-Scoped Prefetch Guards:** `MixedLanguageRenderer` tracks per-request cancellation (`isRequestStopped(reqId)`) and clears pooled worker interrupt state cleanly between tasks, preventing superseded prefetch tasks from warning `"produced no audio"` or retrying alternates after a new utterance starts.

### 2. Audio Look-Ahead Cushion & Underrun Accuracy
* **Jitter Cushion:** Increased `AudioSink` look-ahead pacing bounds (`MIN_LEAD_MS = 115ms`, `LEAD_MS = 160ms`, hardware offset `+70ms`) to absorb transient `READ_SLOW` scheduling/GC jitter on battery-optimized devices without hurting stop responsiveness.
* **Accurate Telemetry:** Resolved `Ending.STOPPED` prior to querying `AudioRoutingHelper.getUnderrunCount()` in `EvvTtsService` so user-stopped requests do not emit false `AudioTrack underrun count` warnings.

### 3. Voice Cache Optimization (`eloquenceCommands`)
* **Eliminated Redundant JNI Resets:** `EvvTtsService` now invalidates `EvvEngine` voice/prosody caches after an utterance only when `eloquenceCommands` is enabled **and** the utterance actually contains a backtick (`` ` ``), preventing unnecessary `applyVoice()` and `setVolumePercent()` calls on every normal TalkBack label.

### 4. Diagnostic Log Timestamp & Persistence Fix
* **Restored Offset Fallback:** `AppLogger.LogEntry.formatLine()` checks `elapsedRealtimeNanos > 0L` before computing `(elapsedRealtimeNanos - processStartNano)`, eliminating frozen negative offsets (`t=+-...ms`) on disk-restored entries from the active session.
* **Monotonic Nano Persistence:** `PersistentLogStore` persists `elapsedRealtimeNanos` alongside backward-compatible 9-field decoding.

---

## 📲 How to Install / Update

1. Download [`IBM Eloquence_1.0.384.apk`](https://github.com/karan12312/IBM-Eloquence-updates/raw/main/IBM%20Eloquence_1.0.384.apk).
2. Open the APK on your Android device and confirm installation.
3. If updating from within the app, navigate to **Settings > Check for Updates** to trigger the built-in OTA updater.

---

## 🔒 Verification & Integrity

Verify the integrity of your downloaded APK using SHA-256:

```bash
# Linux / macOS
sha256sum "IBM Eloquence_1.0.384.apk"

# Windows PowerShell
Get-FileHash -Path "IBM Eloquence_1.0.384.apk" -Algorithm SHA256
```

Expected hash:
`24ed3d0afdb9592ed3fbf9db975a34a8a585145ea649f43407166e645d29b20a`
