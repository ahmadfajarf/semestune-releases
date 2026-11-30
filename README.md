<div align="center">

# Zentra Music

Minimalist, privacy-first cross-platform music, music video, local audio &amp; live radio player for Android &amp; Windows.

[![GPL-3.0 License](https://img.shields.io/badge/License-GPL--3.0-2563EB?style=for-the-badge&logo=gnu&logoColor=white&labelColor=000000)](./LICENSE)
[![Latest Release](https://img.shields.io/github/v/release/ahmadfajarf/zentra-releases?style=for-the-badge&label=Latest%20Release&color=7C3AED&labelColor=000000)](https://github.com/ahmadfajarf/zentra-releases/releases/latest)
[![Total Downloads](https://img.shields.io/github/downloads/ahmadfajarf/zentra-releases/total?style=for-the-badge&label=Total%20Downloads&color=10B981&labelColor=000000)](https://github.com/ahmadfajarf/zentra-releases/releases)

<br />

<img src="./assets/zentra-showcase.png" alt="Zentra Music across Windows &amp; Android" width="100%" />

</div>

---

<div align="center">

## Direct Downloads

[![Android APK v2.8.2-stable](https://img.shields.io/badge/Android%20APK-v2.8.2--stable-16A34A?style=for-the-badge&logo=android&logoColor=white&labelColor=000000)](https://github.com/ahmadfajarf/zentra-releases/releases/latest/download/Zentra-v2.8.2-stable.apk)
[![Windows Installer v2.3.1](https://img.shields.io/badge/Windows%20Installer-v2.3.1-0078D4?style=for-the-badge&logo=windows11&logoColor=white&labelColor=000000)](https://github.com/ahmadfajarf/zentra-releases/releases/latest/download/Zentra-Music-2.3.1-x64-setup.exe)
[![Windows Portable v2.3.1](https://img.shields.io/badge/Windows%20Portable-v2.3.1-6366F1?style=for-the-badge&logo=windows11&logoColor=white&labelColor=000000)](https://github.com/ahmadfajarf/zentra-releases/releases/latest/download/Zentra-Music-2.3.1-portable.exe)

Browse [All Releases &amp; Changelogs](https://github.com/ahmadfajarf/zentra-releases/releases)

</div>

<details>
<summary><strong>SHA-256 Checksums &amp; File Sizes</strong></summary>

<br />

| Platform | Package | Version | File Size | SHA-256 Checksum |
| :--- | :--- | :--- | :--- | :--- |
| **Android (`Android 8.0+`)** | Signed APK (`Zentra-v2.8.2-stable.apk`) | `v2.8.2-stable` (`49`) | `6.77 MiB` (`7,100,635` bytes) | `8135ec25585715814e5fdf76b797fbbdd2ae5ff39fde6f9d653af219f757a795` |
| **Windows (`x64`)** | Setup Installer (`Zentra-Music-2.3.1-x64-setup.exe`) | `v2.3.1` | `4.74 MiB` (`4,971,548` bytes) | `983b1f2d53c0633b4f28bc694e4752d0924861f2f26bddcf45ea47830055bff0` |
| **Windows (`x64`)** | Standalone Portable (`Zentra-Music-2.3.1-portable.exe`) | `v2.3.1` | `11.22 MiB` (`11,762,176` bytes) | `2ffe8f8f754c1c0ecf43e722c6c95c5828bc01b4ed6f5763416830abdf0e80a6` |

Verify on Windows (PowerShell):

```powershell
Get-FileHash .\Zentra-v2.8.2-stable.apk, .\Zentra-Music-2.3.1-x64-setup.exe, .\Zentra-Music-2.3.1-portable.exe -Algorithm SHA256
```

</details>

---

## Highlights

| Capability | Description |
| :--- | :--- |
| **High-Performance Streaming &amp; Local Audio** | Ad-free music, HD music videos, live internet radio, and local device audio (MP3, FLAC, AAC) with built-in 5-band equalizer, sub-bass boost, and spatial audio support. |
| **Word-Synced Lyrics Pipeline** | Multi-source word-level and line-synced lyrics engine with instant in-app translation and romanization support. |
| **Privacy-First Optional Google Sync** | Optionally sign in to sync your YouTube Music playlists, liked songs, library, and personalized Home feed — or listen completely signed out. |
| **Hybrid History &amp; Listening Replay** | Chronological on-device playback log grouped by date, optional authenticated YouTube Music history tab, and yearly/monthly Replay insights. |
| **Multi-Language Support (10 Locales)** | Native localization across English, Indonesian, Malay, Japanese, Korean, Chinese, Spanish, Portuguese, French, and German. |

---

## Privacy &amp; Architecture

- **Anonymous `/player` Streaming:** Audio and video stream resolution stays completely anonymous — session cookies and integration tokens are never attached to stream playback requests.
- **On-Device Encrypted Tokens:** Optional Google session credentials and integration tokens are encrypted at rest on your device using Android KeyStore AES-256-GCM and never written to plaintext preferences.
- **Zero Telemetry:** No analytics SDKs, ad networks, usage tracking, or background profiling.

---

## License

Zentra Music is distributed as free and open software under the **GNU General Public License v3.0 (GPL-3.0)**.
You are free to use, study, share, and modify this software under the terms of the [LICENSE](./LICENSE).

> *Disclaimer: Zentra Music is an independent open-distribution project and is not affiliated with, endorsed by, or officially connected to Google LLC, YouTube, or YouTube Music. All media content, metadata, artwork, and lyrics remain the property of their respective copyright holders.*

---

## Credits &amp; Acknowledgements

Zentra Music gratefully acknowledges the inspiration, open-source ecosystems, and services behind these communities and platforms:

- **Metrolist**
- **BitChord**
- **OpenTune**
- **YouTube Music**
- **Google**
