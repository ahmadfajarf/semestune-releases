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

[![Android APK v2.8.5-stable](https://img.shields.io/badge/Android%20APK-v2.8.5--stable-16A34A?style=for-the-badge&logo=android&logoColor=white&labelColor=000000)](https://github.com/ahmadfajarf/zentra-releases/releases/latest/download/Zentra-v2.8.5-stable.apk)
[![Windows Installer v2.3.4](https://img.shields.io/badge/Windows%20Installer-v2.3.4-0078D4?style=for-the-badge&logo=windows11&logoColor=white&labelColor=000000)](https://github.com/ahmadfajarf/zentra-releases/releases/latest/download/Zentra-Music-2.3.4-x64-setup.exe)
[![Windows Portable v2.3.4](https://img.shields.io/badge/Windows%20Portable-v2.3.4-6366F1?style=for-the-badge&logo=windows11&logoColor=white&labelColor=000000)](https://github.com/ahmadfajarf/zentra-releases/releases/latest/download/Zentra-Music-2.3.4-portable.exe)

Browse [All Releases &amp; Changelogs](https://github.com/ahmadfajarf/zentra-releases/releases)

</div>

<details>
<summary><strong>SHA-256 Checksums &amp; File Sizes</strong></summary>

<br />

| Platform | Package | Version | File Size | SHA-256 Checksum |
| :--- | :--- | :--- | :--- | :--- |
| **Android (`Android 8.0+`)** | Signed APK (`Zentra-v2.8.5-stable.apk`) | `v2.8.5-stable` (`52`) | `6.70 MiB` (`7,029,407` bytes) | `f1cbbe5d1730f07a399524b2c24b549b8ac85a1ba36c6d4e5094498be634285f` |
| **Windows (`x64`)** | Setup Installer (`Zentra-Music-2.3.4-x64-setup.exe`) | `v2.3.4` | `4.67 MiB` (`4,893,870` bytes) | `65a73dc170a8becc4ca5e12a1c9d681f6cafc19246e6902e78db56b071f1a4ff` |
| **Windows (`x64`)** | Standalone Portable (`Zentra-Music-2.3.4-portable.exe`) | `v2.3.4` | `10.98 MiB` (`11,511,296` bytes) | `065e27b28689e874e46cee978aaf9a0e6b0e1f16c75a6f4a4f49acf02a9966f0` |

Verify on Windows (PowerShell):

```powershell
Get-FileHash .\Zentra-v2.8.5-stable.apk, .\Zentra-Music-2.3.4-x64-setup.exe, .\Zentra-Music-2.3.4-portable.exe -Algorithm SHA256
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
