# AliChat Changelog

All notable upgrades and fixes for each public Android release of **AliChat** are documented here.

---

## v0.1.2 (`versionCode 3`) — 2026-12-27

**Download:** [AliChat-v0.1.2-release.apk](https://github.com/Sayyednaa/Alichat-Release/releases/download/v0.1.2/AliChat-v0.1.2-release.apk)  
**SHA-256:** `e99ff6cdc7cfda8d33182bec6a3b7e3f27461a68061ade77efd6fc7d242600bc`

### Security Hardening
- **Verified OTA Installs:** Added native streaming SHA-256 checksum verification before launching the Android package installer; mismatched/corrupted downloads are deleted automatically.
- **PIN Lock Protection:** Added persistent brute-force rate limiting (cooldown after 5 failed attempts) and upgraded Chat/App Lock PIN hashing to a key-stretched `v2` format with seamless auto-migration from `v1`.
- **WebView & Network Hardening:** Restricted Live Map WebView origins to HTTPS-only, disabled file/mixed-content access, sanitized avatar URLs, and blocked cleartext HTTP traffic in the release manifest.
- **LAN Socket Limits:** Added read timeouts and a payload size cap on incoming local Wi-Fi TCP frames to prevent hangs or memory abuse.

### Extra Secure Mode & Face Guard
- **AI Camouflage + On-Device Face Guard:** Disguises protected chats under deterministic AI aliases (`tutor`, `flashcards`, `recipes`, `productivity`), with on-device CameraX + ML Kit recognition, Keystore-encrypted 128-dim descriptors, `FLAG_SECURE`, and flip-face-down panic lock.
- **Hidden Access:** Moved Extra Secure Mode under **Settings → Privacy**, hidden behind 5 taps on **Version** in **Settings → App info**, with a scrollable protected-chats list.
- **Live 5-Angle Video Scanner:** Replaced manual capture with a live front-camera scanner featuring green alignment guidelines, sweeping scan line, live face-box/landmark tracking, and 5 guided angles (center, left, right, up, down) with zero photos saved.
- **Scanner Fixes:** Resolved a `FacePreviewContainer` constructor crash, prevented CameraX modal layout timeouts and duplicate binds, and matched `4:3` preview/analyzer aspect ratios for accurate green box alignment.
- **Silent Locked Calls:** Incoming online, group, and local Wi-Fi calls for locked Extra Secure Mode chats never display a call screen, ring, or vibrate; active protected calls disguise name, photo, and video unless verified by Face Guard.
- **Stability & Speed:** Fixed rotated face-crop sampling, blink-sensitive liveness false locks, low-light/head-angle thresholds, added faster initial polling, and added a 60-second grace window after fingerprint/PIN unlock. *(Re-scan your 5 face angles once after upgrading for fastest recognition.)*

### UI, Calling & Messaging Upgrades
- **Floating Pill Composer:** Redesigned the chat typing bar into a floating pill with `+` inside left and a separate circular mic/send button.
- **Status Bar & Contrast:** Fixed translucent status bar overlapping top navbars and improved message bubble text/background contrast across Light, Dark, and Liquid Glass themes.
- **Calling Polish:** Added fresh-install full-screen call and overlay permission prompts, slide-to-answer/decline control (clean labels), and saved contact names + profile photos on call screens.
- **Contacts & Actions:** Show device-saved contact names in push/local notifications and chat headers, added message **Copy** + long-press haptics, tappable profile photo viewer, contact info screen, and **Save to device contacts** for unsaved numbers.

---

## v0.1.1 (`versionCode 2`) — 2026-12-26

**Download:** [AliChat-v0.1.1-release.apk](https://github.com/Sayyednaa/Alichat-Release/releases/download/v0.1.1/AliChat-v0.1.1-release.apk)  
**SHA-256:** `5bee8489fefe633380d11f78727c44a4c64c37cfbaa958e0cb7c7b84e4d830a5`

### Fixes & Improvements
- Fixed private local/Bluetooth chats leaking across newly connected peers.
- Offline messages persist with a clock icon and automatically flush every 4 seconds once internet returns.
- Faster offline cold startup using cached session and conversations with Nearby offline chat access.
- Fixed misplaced shadow cutout on the New chat `+` button in Liquid Glass mode.
- Made inline call history cards in chats read-only so tapping does not accidentally place a call.

---

## v0.1.0 (`versionCode 1`)

### Initial Public Release
- Real-time 1:1 and group messaging, media sharing, voice notes, and statuses.
- Online and local Wi-Fi voice/video calling with audio route selector (Bluetooth, earpiece, speaker).
- Offline local network / Bluetooth messaging (Nearby mode).
- Live location map with satellite/street view and Android share-target support.
- English, Hindi, and Urdu language support, Chat Lock / App Lock with fingerprint & device PIN, and OTA updater.
