# IBM Eloquence for Android — Official Release & Updates Repository

Official distribution repository and OTA update manifest host for **IBM Eloquence TTS for Android**.

---

## 🚀 Latest Release: v1.0.379 (Build 380)

* **Release Date:** October 31, 2026
* **Package Name:** `com.karan.eloquence`
* **Direct Download:** [IBM Eloquence_1.0.379.apk](https://github.com/karan12312/IBM-Eloquence-updates/raw/main/IBM%20Eloquence_1.0.379.apk)
* **File Size:** 52.05 MB (54,581,164 bytes)
* **SHA-256 Checksum:** `f65fde52a7aef31715fe83080a8ede3567080e55b0dc96ba5b394f433e0aaf65`

---

## 📋 What's New in v1.0.379

### 1. 16-Bit Audio Saturation (Pops & Crackles Resolved)
* **Eliminated Sign-Flip Overflow:** Replaced integer truncation with true 16-bit saturation in the native synthesizer output (`stb_sendSamplesToUser`). High-energy glottal pulses, loud vowels at elevated pitches, and capitalized spelled acronyms (e.g., "NASA", "IBM", "FBI") no longer overflow ±32,767 or produce sign-flipped clicking, pop artifacts, or crackle.
* **Tested & Verified Baseline:** Measured on physical test devices with clean high-frequency baseline drop from -27 dBFS back to natural noise floor (-48 dBFS), maintaining 100% byte-identical audio for in-range waveforms.

### 2. Punctuation Handling & Intonation Preservation
* **Preserved Number Signs:** Custom punctuation mode now builds reliably from baseline presets so signs attached to numbers (`-5`, `50%`, `$5`) are never unintentionally dropped.
* **Intact Clause Pauses & Rising Tone:** Sentence punctuation (`:`, `;`, `!`, `?`) keeps clause boundaries and rising pitch questions intact in Most/All verbosity settings.
* **Unicode Minus:** Full support for Unicode minus symbol across all punctuation presets.

### 3. Dedicated Number Reading Voice
* **Dedicated Number Switcher:** Introduced Number Reading Voice configuration (Automatic, Primary Eloquence, or Secondary Language Profile), replacing legacy separate emoji/punctuation selector confusion.
* **Pinned Routing:** Pinned speech chunks prevent secondary engines from stealing numbers during mixed-language synthesis.

### 4. Settings UI & Speech Engine Alignment
* **Direct Engine Feature Controls:** Direct toggles added for Clock Time reading, SSML stripping, heteronym correction, voice switching mode, and Low Latency Mode on the main dashboard.
* **Dynamic Resume Synchronization:** Main screen reloads settings cleanly on resume to reflect submenu modifications and instant preview updates.

### 5. Multilingual Engine Optimization
* **Secondary Engine Prefetching:** Low-latency chunking and prefetching for secondary TTS pieces to deliver smooth language handoffs without stutter.

---

## 📲 How to Install / Update

1. Download [`IBM Eloquence_1.0.379.apk`](https://github.com/karan12312/IBM-Eloquence-updates/raw/main/IBM%20Eloquence_1.0.379.apk).
2. Open the APK on your Android device and confirm installation.
3. If updating from within the app, navigate to **Settings > Check for Updates** to trigger the built-in OTA updater.

---

## 🔒 Verification & Integrity

Verify the integrity of your downloaded APK using SHA-256:

```bash
# Linux / macOS
sha256sum "IBM Eloquence_1.0.379.apk"

# Windows PowerShell
Get-FileHash -Path "IBM Eloquence_1.0.379.apk" -Algorithm SHA256
```

Expected hash:
`f65fde52a7aef31715fe83080a8ede3567080e55b0dc96ba5b394f433e0aaf65`
