# RAQİB — Halal Visual Browser for Android

<p align="center">
  <strong>Bilinçle gezin. Gözünü koru.</strong><br/>
  <em>Browse with purpose. Protect your gaze.</em>
</p>

<p align="center">
  <img alt="Version" src="https://img.shields.io/badge/version-1.0.1-10B981?style=for-the-badge" />
  <img alt="100% Free" src="https://img.shields.io/badge/Price-100%25%20Free%20Forever-10B981?style=for-the-badge" />
  <img alt="Android" src="https://img.shields.io/badge/Android-8.0%20--%2016%20(API%2026--36)-1F242B?style=for-the-badge" />
  <img alt="APK Size" src="https://img.shields.io/badge/Signed%20APK-56.55%20MB-059669?style=for-the-badge" />
  <img alt="Edge Store" src="https://img.shields.io/badge/Microsoft%20Edge-Live%20in%20Store-0078D4?style=for-the-badge" />
  <img alt="Firefox Store" src="https://img.shields.io/badge/Firefox%20Add--ons-Live%20in%20Store-FF7139?style=for-the-badge" />
  <img alt="Privacy" src="https://img.shields.io/badge/Developer%20Telemetry-0%20Bytes-0F172A?style=for-the-badge" />
  <img alt="Languages" src="https://img.shields.io/badge/Languages-10%20Built--In-334155?style=for-the-badge" />
</p>

<p align="center">
  <img src="docs/assets/hero-showcase.png" alt="RAQİB v1.0.1 Android Interface Showcase" width="820" />
</p>

**RAQİB** is a **100% free forever**, ad-free, privacy-first visual & acoustic protection browser for Android (signed universal APK `56.55 MB` bundling native ONNX Runtime AI for `arm64-v8a` / `armeabi-v7a` / `x86_64` — **zero subscriptions, paywalls, or telemetry**) featuring **On-Device AI Music Shield / Music Blocker (-135 dB)** — plus official **Manifest V3 Browser Extensions Live on both Microsoft Edge Add-ons and Mozilla Firefox Add-ons (plus Brave/Chromium ZIP)** — engineered for calm, distraction-free, and fast browsing.

> **Official Distribution & Documentation Repository:** This public repository hosts the 10-language interactive showcase site (Vercel & GitHub Pages), official signed release APKs, desktop browser extensions, SHA-256 checksums, 10-language Privacy Policy, and cryptographic verification details. Source code is proprietary (`All Rights Reserved`).

---

## Official Links

* **10-Language Showcase Website (Vercel):** https://raqib-browser.vercel.app/
* **Microsoft Edge Add-ons Store (Live 1-Click Install):** https://microsoftedge.microsoft.com/addons/detail/raqi%CC%87b-%E2%80%94-halal-visual-shie/gkebimegcelcjcanaogpkabbpgdakbce
* **Mozilla Firefox Add-ons Store (Live 1-Click Install):** https://addons.mozilla.org/firefox/addon/raqib-halal-visual-shield/
* **Download Official Release (`v1.0.1` — Signed Android APK + Extensions):** https://github.com/TalibTRB/raqib-browser/releases/latest
* **10-Language Privacy Policy (HTTPS):** https://raqib-browser.vercel.app/privacy
* **Security, Privacy & Network Transparency Policy:** [SECURITY.md](SECURITY.md)

---

## Complete Feature Overview

* **Instant Zero-Flash Strict Visual Blur (`t = 0 ms`):** Blurs `<img>`, `<picture>`, `<canvas>`, `<video>` thumbnails, avatars, CSS backgrounds, and Shadow DOM media before paint. Hold any blurred image for instant **Peek-to-Unblur**, tap a YouTube card for intentional blurred-or-clear viewing, or manage per-site whitelist/blacklist rules and blur intensity (`0–40 px`).
* **Hybrid On-Device AI Music Shield (100% Offline, MIT / Apache-2.0):** Combines **DPDFNet-4 (Apache-2.0)** + **Silero VAD (MIT)** + **521-Class YAMNet (Apache-2.0)** locally inside Chromium WebView (`RaqibAudioBridge`) and full-length YouTube/X **Media3** playback (`MergingMediaSource` + HLS sniffer) plus optional **Spleeter 2-Stem (MIT)** Studio separation — crushing musical instruments while keeping continuous fluent human speech and natural sound (footsteps, wind, impacts) intact.
* **3 Selectable Browser Profiles (Adult Full • Kids & Family • Lite):** Choose your profile at first launch or anytime in *Settings → System*. **Kids & Family Mode** enforces stealth background curfew, daily screen-time budgets, per-site rules, 7 category filters / Strict Allowlist, YouTube Safe lock, and Blur/AdBlock minimums with zero visible parental UI until unlocked via secret PIN gesture. **Lite Mode** offers a streamlined browser without Islamic modules while keeping Strict Visual Blur, Halal Shield, and AdBlock 100% active.
* **Mandatory Halal Shield & Fast Aho-Corasick AdBlock:** Offline compiled binary trie (`< 8 ms` load) blocks explicit, gambling, and malicious domains, enforces SafeSearch, flags IDN homograph lookalikes, blocks ads, trackers, cookie banners, pop-ups, and app-nag bars, and strips URL tracking parameters.
* **Native In-Page DOM Translation Engine & Clean Guest Session:** Translates pages directly in-place without breaking logins (`Original ↔ Translated` bar), alongside an isolated `MULTI_PROFILE` Clean Guest Session with hardware `FLAG_SECURE`.
* **Compact 5-Column Menu, Floating Media Dock & 10 Languages:** Fast category drawers (**All / General / Tools / Media / Islamic**), automatic omnibus media dock (Speed, Mute, Background Play, Audio-Only Focus, Voice Boost, 5-Band EQ, A-B Loop, Sleep Timer), Hijri & Study tools, and built-in **TR • EN • AR (RTL) • KU • DE • ID • MS • ES • FR • IT**.

---

## Automatic Updates on Android (Obtainium)

You can track and install official signed RAQİB updates directly from GitHub Releases using **[Obtainium](https://obtainium.imranr.dev/)**:
1. Open Obtainium → **Add App**.
2. Enter: `https://github.com/TalibTRB/raqib-browser`
3. Obtainium automatically detects new signed APK releases and verifies cryptographic continuity against our permanent signing key.

---

## Verify Official Release Signatures

Every official APK published on GitHub Releases is signed with our permanent 4096-bit RSA key (`APK Signature Scheme v2 + v3`):

* **Package ID:** `com.raqib.browser`
* **APK SHA-256:** `5f17c658803666fa05127ff08c9bbb4dcff4af6a13c9b232f15c131d687db150`
* **Certificate `SHA-256`:** `F7:0D:88:EA:F2:AB:21:9C:2F:F8:72:6E:2C:D5:B6:EF:2F:9E:A7:93:0E:AF:5F:A8:D1:85:C3:13:95:BA:4C:A5`
* **Certificate `SHA-1`:** `26:CF:58:A0:70:C8:AD:52:54:1D:6F:A1:38:C2:F5:63:5F:8B:08:7C`

Verify locally:
```bash
sha256sum -c SHA256SUMS.txt
apksigner verify --verbose --print-certs RAQIB-v1.0.1-signed-release.apk
```

---

## Desktop Browser Extensions (Microsoft Edge Store • Firefox Add-ons • Brave)

Both **100% free** Manifest V3 packages include `t = 0 ms` Strict Visual Blur, Peek-to-Unblur (`Alt+Hover` or press & hold), **152** Mandatory Halal Shield + SafeSearch rules, **249** Ad & Tracker network rules, YouTube Focus Shield, and 5 built-in languages (`TR • EN • AR • KU • DE`):

* **Microsoft Edge (Official 1-Click Store Install — LIVE!):** [Install from Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/raqi%CC%87b-%E2%80%94-halal-visual-shie/gkebimegcelcjcanaogpkabbpgdakbce)
* **Mozilla Firefox (Official 1-Click Store Install — LIVE!):** [Install from Firefox Add-ons](https://addons.mozilla.org/firefox/addon/raqib-halal-visual-shield/) (manual `.zip` package also on GitHub Releases)
* **Brave / Chromium Manual (`RAQIB-Extension-v1.0.0-Edge-Brave.zip`):** Unzip → open `brave://extensions` → enable **Developer Mode** → **Load unpacked**.

---

## Release Notes

### `v1.0.1` (2026-12-03)
* **In-App Updater & Direct APK Auto-Install:** Added `versionCode` comparison alongside `versionName` in `AppUpdateChecker`, and enabled automatic Package Installer launch immediately when an in-app update APK finishes downloading (auto-resuming installation once *"Install unknown apps"* permission is granted).
* **Zero-Leakage Lookahead Music Shield Upgrade (`OnnxStreamingShieldEngine`):** Added a fail-closed startup/post-seek gate (`yamnetEvaluatedOnce`), a `160 ms` audio lookahead buffer synchronized with YAMNet classification, multi-class `sumMusic` + tighter `maxMusic` thresholds, a `2.4 s` music tail lock for quiet piano/credits intervals, and strict suppression of raw natural-sound passthrough whenever human speech is active.

### `v1.0.0` (2026-12-02 — Official Public Launch)
* **Hybrid On-Device AI Music Shield (`DPDFNet-4` Apache-2.0 + `YAMNet 521-Class` Apache-2.0 + `Silero VAD` MIT + `RaqibAudioBridge`):** Live zero-telemetry on-device audio processing for YouTube, X, and web streams plus full-length **Media3** playback (`MergingMediaSource` + HLS sniffer) and optional **Spleeter 2-Stem (MIT)** Studio mode. Delivers fluent, uninterrupted human speech (`0.97` RMS preservation) and preserves non-musical natural sound (`0.90` whoosh/thud, `0.89` footsteps verified on Android 16) while crushing pure background instruments (`113.77–135.44 dB` verified).
* **Zero-Flash `t = 0 ms` Strict Visual Blur, Halal Shield & Aho-Corasick AdBlock:** Instant CSS + Constructable Shadow DOM blur, hold-to-peek unblur, permanent explicit/gambling domain blocking, SafeSearch enforcement, IDN homograph warnings, and `< 8 ms` binary-trie ad/tracker filtering.
* **3 Selectable Profiles (Adult Full • Stealth Kids & Family • Lite Mode) & 10 Built-In Languages:** Full PBKDF2-SHA256 PIN stealth parental suite (screen-time limits, sleep curfew, per-site rules, 7 category filters / Strict Allowlist, Blur/Music/Incognito locks), minimalist Lite Mode without Islamic modules, compact 5-column categorized menu, contextual floating media dock, and full localization across **TR, EN, AR (RTL), KU, DE, ID, MS, ES, FR, IT**.

---

## Deploy Showcase to Vercel (1 Click)

This repository ships with a pre-configured [`vercel.json`](vercel.json) (`"outputDirectory": "docs"`, `"cleanUrls": true`, security & asset cache headers). Simply import `TalibTRB/raqib-browser` in [Vercel](https://vercel.com/new) and click **Deploy** — zero build step required.

---

## License

Copyright © 2026 **RAQİB Browser (`TalibTRB`)**. All Rights Reserved. See [LICENSE](LICENSE).
