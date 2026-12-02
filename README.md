# RAQİB — Halal Visual Browser for Android

<p align="center">
  <strong>Bilinçle gezin. Gözünü koru.</strong><br/>
  <em>Browse with purpose. Protect your gaze.</em>
</p>

<p align="center">
  <img alt="Version" src="https://img.shields.io/badge/version-2.3.0-10B981?style=for-the-badge" />
  <img alt="Android" src="https://img.shields.io/badge/Android-8.0%20--%2016%20(API%2026--36)-1F242B?style=for-the-badge" />
  <img alt="APK Size" src="https://img.shields.io/badge/Signed%20APK-56.55%20MB-059669?style=for-the-badge" />
  <img alt="Edge Store" src="https://img.shields.io/badge/Microsoft%20Edge-Live%20in%20Store-0078D4?style=for-the-badge" />
  <img alt="Privacy" src="https://img.shields.io/badge/Developer%20Telemetry-0%20Bytes-0F172A?style=for-the-badge" />
  <img alt="Languages" src="https://img.shields.io/badge/Languages-10%20Built--In-334155?style=for-the-badge" />
</p>

<p align="center">
  <img src="docs/assets/hero-showcase.png" alt="RAQİB v2.1.0 Android Interface Showcase" width="820" />
</p>

**RAQİB** is a privacy-first, distraction-free visual & acoustic protection browser for Android (signed universal APK `56.55 MB` bundling native ONNX Runtime AI for `arm64-v8a` / `armeabi-v7a` / `x86_64`, zero ad/analytics bloatware) — plus official **Manifest V3 Browser Extensions for Microsoft Edge (Live on Microsoft Edge Add-ons Store!), Brave, and Firefox** — engineered for calm, distraction-free, and fast browsing.

> **Official Distribution & Documentation Repository:** This public repository hosts the 10-language interactive showcase site (Vercel & GitHub Pages), official signed release APKs, desktop browser extensions, SHA-256 checksums, 10-language Privacy Policy, and cryptographic verification details. Source code is proprietary (`All Rights Reserved`).

---

## Official Links

* **10-Language Showcase Website (Vercel):** https://raqib-browser.vercel.app/
* **Microsoft Edge Add-ons Store (Live 1-Click Install):** https://microsoftedge.microsoft.com/addons/detail/raqi%CC%87b-%E2%80%94-halal-visual-shie/gkebimegcelcjcanaogpkabbpgdakbce
* **Download Latest Release (`v2.3.0` — Signed Android APK + Extensions):** https://github.com/TalibTRB/raqib-browser/releases/latest
* **10-Language Privacy Policy (HTTPS):** https://raqib-browser.vercel.app/privacy
* **Security, Privacy & Network Transparency Policy:** [SECURITY.md](SECURITY.md)

---

## Complete Feature Overview

* **Instant Zero-Flash Strict Visual Blur (`t = 0 ms`):** Blurs `<img>`, `<picture>`, `<canvas>`, `<video>` thumbnails, avatars, CSS backgrounds, and Shadow DOM media before paint. Hold any blurred image for instant **Peek-to-Unblur**, or manage per-site whitelist/blacklist rules and blur intensity (`0–40 px`).
* **Mandatory Halal Shield & Safe Browsing:** Permanent network-level blocking for explicit, gambling, and malicious domains; SafeSearch enforcement; IDN homograph phishing alerts; anti-cryptojacking shield; and dangerous download inspection.
* **Fast Aho-Corasick Ad, Tracker & Annoyance Shield:** Offline compiled binary trie (`< 8 ms` load) blocks ads, trackers, cookie banners, pop-ups, and app-nag bars while stripping URL tracking parameters automatically.
* **Native In-Page DOM Translation Engine:** Translates webpages directly in-place without leaving the page or breaking logins, with an instant floating `Original ↔ Translated` toggle bar.
* **Clean Guest Session (*Misafir / Temiz Oturum*):** Isolated Chromium `MULTI_PROFILE` session for a 2nd/family account or unbiased lookups with zero saved history, zero cache, hardware `FLAG_SECURE`, and always-on Strict Blur + Halal Shield.
* **Unified Dark & Light Mode Sync:** Synchronizes browser chrome, dialogs, and websites cleanly between Dark (white ink) and Light (black ink) while preserving visual blur clarity.
* **Pro In-Site Search & Smart Quick-Search Bangs:** Diacritics-tolerant in-page search with jump list, instant Omnibox quick-search chips (`Google`, `YouTube`, `Turath`, `Tafsir`, `Hadith`, `Almaany`), `!t` / `!tf` / `!h` / `!a` / `!yt` bangs, and offline calculator/unit/timezone converter.
* **Scholar & Productivity Suite:**
  * Pure Offline **Hijri Calendar**, **Hatim Tracker**, **Zakat & Hijri Converter**, and optional **Arabic Istighfar Reminder** popup
  * **Screenshot Studio** (straight strip highlighter, censor box, crop, arrows, annotations) & **Auto-Fit Quote Card Studio**
  * **Reader Mode**, **Text-Only Mode**, **Dual Split View**, **Offline Notes**, **Internal PDF Viewer & Save as PDF**, **QR Scanner & Generator**, **Element Zapper**, and **Tab Workspaces**
  * **Uninterrupted Web Audio & Media3 Suite:** Background audio/lecture playback, Voice Boost, 5-Band WebAudio EQ, playback speed, customizable bottom toolbar, and a 7-step interactive first-launch guided tour (with long-press gesture shortcuts)
* **100% On-Device Privacy & 10 Languages:** Zero accounts, zero analytics SDKs, hardware-backed Android Keystore (AES-GCM) encryption, `allowBackup=false`, built-in **Turkish (`tr`), English (`en`), Arabic (`ar` full RTL), Kurdish (`ku` Kurmancî), German (`de`), Indonesian (`id`), Malay (`ms`), Spanish (`es`), French (`fr`), and Italian (`it`)**.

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
* **Certificate `SHA-256`:** `F7:0D:88:EA:F2:AB:21:9C:2F:F8:72:6E:2C:D5:B6:EF:2F:9E:A7:93:0E:AF:5F:A8:D1:85:C3:13:95:BA:4C:A5`
* **Certificate `SHA-1`:** `26:CF:58:A0:70:C8:AD:52:54:1D:6F:A1:38:C2:F5:63:5F:8B:08:7C`

Verify locally:
```bash
sha256sum -c SHA256SUMS.txt
apksigner verify --verbose --print-certs RAQIB-v2.3.0-signed-release.apk
```

---

## Desktop Browser Extensions (Microsoft Edge Store • Brave • Firefox)

Both Manifest V3 packages include `t = 0 ms` Strict Visual Blur, Peek-to-Unblur (`Alt+Hover` or press & hold), **152** Mandatory Halal Shield + SafeSearch rules, **249** Ad & Tracker network rules, YouTube Focus Shield, and all 5 languages (`TR • EN • AR • KU • DE`):

* **Microsoft Edge (Official 1-Click Store Install — LIVE!):** [Install from Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/raqi%CC%87b-%E2%80%94-halal-visual-shie/gkebimegcelcjcanaogpkabbpgdakbce)
* **Brave / Chromium Manual (`RAQIB-Extension-v1.0.0-Edge-Brave.zip`):** Unzip → open `brave://extensions` → enable **Developer Mode** → **Load unpacked**.
* **Mozilla Firefox (`RAQIB-Extension-v1.0.0-Firefox.zip`):** Submitted to Firefox Add-ons (AMO review in progress) — or load locally via `about:debugging#/runtime/this-firefox`.

---

## Changelog

### `v2.3.0` (2026-12-02)
* **Zero False-CORS WebView Audio Capture Overhaul (`AUDIO_EQ_DSP_SCRIPT` + `RaqibAudioBridge`):** Removed the early silence kill-switch (`corsZeroFrames`) that falsely disabled ONNX Music Shield during silent video intros (such as 7-second movie intro cards on YouTube), upgraded capture to 21 ms `ScriptProcessorNode(1024)`, enabled `RaqibAudioBridge` for embedded `<iframe>` players, added non-destructive CORS probing + automatic `crossOrigin="anonymous"` pre-hooks on supported CDNs, and eliminated raw unfiltered speaker leakage while AI is active.
* **Verified End-to-End Against Real Cartoon Orchestra & WebView Silent Intros on Android 16:** Verified `134.74 dB` suppression on pure violin/flute score while keeping Turkish dubbing voice clear (`0.942` RMS ratio), plus live 2.5 s silent-intro Chromium WebView `ArrayBuffer` PCM streaming into `DPDFNet-4` + `Silero VAD` (`32/32` Android 16 tests + `157/157` unit tests passing).

### `v2.2.0` (2026-12-02)
* **True Live On-Device AI WebView Audio Bridge (`RaqibAudioBridge` + `DPDFNet-4` Apache-2.0 + `Silero VAD` MIT):** YouTube, X, and web `<video>`/`<audio>` streams now route real binary `ArrayBuffer` PCM directly through on-device neural `DPDFNet-4` + `Silero VAD` into a low-latency Android `AudioTrack` (~40–65 ms), removing harmonic background music cleanly (`>= 18–120 dB` verified on Android 16) while preserving human speech, melodic recitation, and **Natural Sound**.
* **Full-Length YouTube / X Internal Media3 Player (`MergingMediaSource` + Network Stream Sniffer + HLS):** Fixed 5-second silent preview clipping and `MediaExtractor` header failures — RAQİB now pairs full deciphered adaptive `video + audio` YouTube streams and X/web HLS `.m3u8` / `.mp4` streams with browser headers (`User-Agent` / `Cookie` / `Referer`) inside Media3 for instant, full-length lip-synced playback with live `DPDFNet-4` filtering and optional **Spleeter 2-Stem (MIT)** Studio separation.
* **Clean Natural Sound Terminology:** Simplified toggle phrasing across all 10 built-in languages cleanly to *Keep Natural Sound* (*Doğal Sesleri Koru*).

### `v2.1.0` (2026-12-02)
* **Dual-Layer On-Device AI Music Shield (*Müzik Kalkanı* — 100% Offline, 0 Cloud):** Introduced on-device streaming speech enhancement (`Silero VAD`), Studio stem separation, unified Web Audio graph, SponsorBlock `music_offtopic` skipping, Child Profile Music Shield lock, and MIT/Apache-2.0 Open-Source Licenses viewer.
* **Complete Brand Localization Polish:** Uses plain **RAQİB** across all 9 Latin-script locales and **راقب** in Arabic UI mode (`LTR`/`RTL`).

### `v2.0.0` (2026-12-02)
* **3 Selectable Browser Profiles (Full • Kids & Family • Lite):** Choose your profile at first launch or switch anytime in *Settings → System*: **Adult Full Mode** (complete suite + Islamic tools), **Kids & Family Mode**, and **Lite Mode** (minimalist UI without Islamic reminders, Hatim, Zakat, or Hijri widgets while keeping Strict Visual Blur, Halal Shield, and AdBlock 100% active).
* **PIN-Protected Stealth Kids & Family Engine:** Runs invisibly in the background with ZERO visible parental UI or restriction leaks in Settings, Menu, or calm stealth block pages — unlocked only by holding the **RAQİB Home logo for 3 seconds** or typing `@ebeveyn` / `@parent` / `@eltern` / `@walid` / `@orangtua` / `@ibubapa` / `@padres` / `@genitori` + a local PBKDF2-SHA256 PIN.
* **Real End-to-End Family Enforcement:** Sleep curfew hours, daily total screen-time limit (+ quick bonus minutes), per-site `Allow` / `Block` / `Time Limit` rules, curated 7-category filter vs. Strict Allowlist Only mode, YouTube Safe lock, Strict SafeSearch, Incognito & Download locks, minimum Blur radius protection, and backup-scrubbed PINs.

### `v1.6.0` (2026-12-02)
* **10 Built-In Languages & Native Polish:** Expanded from 5 to **10 full built-in languages** (`TR`, `EN`, `AR RTL`, `KU`, `DE`, `ID Bahasa Indonesia`, `MS Bahasa Melayu`, `ES Español`, `FR Français`, `IT Italiano`) with polished, natural German and multilingual terminology across the browser and showcase site.
* **Compact 5-Column Categorized Menu:** Tighter 5-column power menu with 1-tap category drawers (**All / General / Tools / Media / Islamic**) alongside the icon-only Dark/Light switch.
* **Contextual Floating Media Dock:** Appears automatically when HTML5 video/audio is active or detected and expands into an omnibus drawer (Speed, Mute, Background Play, Audio-Only Focus, Voice Boost, 5-Band EQ, A-B Loop, Sleep Timer, Download/ExoPlayer).
* **Same-Ecosystem Pop-ups, Download Flows & Session Persistence:** Fixed Family Link → YouTube controls & site download pop-ups cleanly, blocked cross-site pop-ups now offer an *"Open"* pill, persistent X.com/OAuth session cookies flush across lifecycle transitions, and *Settings → Data* separates **History Only**, **Cache Only**, and **Cookies & Sign-Ins**.

### `v1.5.0` (2026-11-27)
* **Light-Speed Core Architecture:** Activated AGP Startup & Baseline Profiles (`startup-prof.txt`), Binary Trie v6 O(1) ad/tracker indexing, single-pass Halal Shield matching, WeakMap CSSOM + 2-phase FastDOM Visual Blur & Universal Dark Mode engines, zero-flash MRU tab switching, and GPU-accelerated UI gestures.
* **Touch-Scroll & Keyboard Reliability Fixes:** Resolved nested carousel `pan-x`/`pan-y` scroll deadlocks over product images (such as Hepsiburada product strips) and fixed WebView touch-mode IME focus loss so the soft keyboard opens reliably on Hepsiburada, Trendyol, and Google search fields even after clearing queries or switching tabs.
* **Open in Background Tab:** Added **"Open in background tab"** (*Arka planda yeni sekmede aç*) plus quick Copy/Share link actions to the link long-press menu across all 5 languages (`TR / EN / AR / KU / DE`).

### `v1.4.2` (2026-11-27)
* Switched YouTube Dark Mode to its fast native dark path with zero dark-overlay flash, faster video startup, and instant single-tap manual Next (`>|`) transitions while keeping ad blocking, post-end autoplay lock, and visual blur 100% active.
* Added a 1-tap icon-only Dark / Light Mode toggle directly at the top of the Browser Menu that smoothly synchronizes browser chrome, system bars, all tabs, Split View, Link Preview, and websites.
* Eliminated Omnibox suggestion list flicker while typing so Google search suggestions update smoothly in place letter-by-letter.

### `v1.4.1` (2026-11-27)
* Upgraded universal Dark & Light website rendering with full contrast protection across buttons, tabs, pills, gradients, and dynamic SPA sites (`prefers-color-scheme` sync included).
* Enabled single-tap clear playback for intentionally clicked YouTube video cards while keeping previews, ads, auto-playing videos, and the strict *"Keep Playing Videos Blurred"* toggle blurred.
* Added fast text-only Google search autocomplete in normal tabs (toggleable in Settings, always off in Clean Guest Session) and streamlined first launch to 2 screens with an optional Quick Guide button.

### `v1.4.0` (2026-11-27)
* Deep Wave 2 platform hardening across App Lock, Password Vault, QR preview verification, Clean Guest Session isolation, and full-surface privacy shields.
* Major UI fluidity & performance upgrades: faster Compose rendering, indexed Room v3 storage, lighter tab/article memory footprint, and stronger YouTube & ad/tracker protection.
* Refined 5-language first-launch greeting and mindfulness reminder presentation, plus expanded Site Permissions, localized Hijri tools, and safety confirmations.

### `v1.3.0` (2026-11-26)
* Comprehensive security hardening across URL validation, bridge isolation, PIN protection, and release checksum verification.
* Upgraded visual blur against tampering, kept auto-playing videos blurred, and added a new "Keep Playing Videos Blurred" strict toggle.
* Reduced ad-blocker memory usage and improved pop-up blocking, download handling, and background battery efficiency.

### `v1.2.0` (2026-11-26)
* Strengthened YouTube ad blocking, post-video playback protection, and Wi-Fi/mobile consistency.
* Rebuilt full-page Save as PDF for long articles and refined audio reader speed and voice controls.
* Streamlined menu search, upgraded home-screen shortcuts with 3D glass icons, and set quick-scroll buttons off by default.

### `v1.1.6` (2026-11-26)
* Added automatic in-app update pop-up alerts (checks anonymously at most once every 24 hours; toggleable in *Settings → System*).
* Upgraded in-page and selected-text translation with bilingual reading mode, optional hardware-encrypted AI / DeepL support, built-in API Setup Guide, and live active model discovery.

### `v1.1.2` (2026-11-26)
* Improved Google Sign-In & 2FA compatibility, public Downloads visibility for saved PDFs, and added zoom/pan + fast page scrubbing to the internal PDF viewer.

### `v1.1.1` (2026-11-26)
* Improved in-app APK update installation, clickable download notifications, and broad memory/performance optimizations.

### `v1.1.0` (2026-11-26)
* Added in-page selected text translation, upgraded Reader Mode (with automatic Arabic RTL), audio reading, Password Vault upgrades, and PDF highlighting tools.

### `v1.0.0` (2026-11-25)
* Initial signed Android release, uninterrupted background audio, and official desktop browser extensions for Edge, Brave, and Firefox.

---

## Deploy Showcase to Vercel (1 Click)

This repository ships with a pre-configured [`vercel.json`](vercel.json) (`"outputDirectory": "docs"`, `"cleanUrls": true`, security & asset cache headers). Simply import `TalibTRB/raqib-browser` in [Vercel](https://vercel.com/new) and click **Deploy** — zero build step required.

---

## License

Copyright © 2026 **RAQİB Browser (`TalibTRB`)**. All Rights Reserved. See [LICENSE](LICENSE).
