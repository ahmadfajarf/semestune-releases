<div align="center">

# SemesTune

Minimalist, privacy-first cross-platform music, music video, local audio &amp; live radio player for Android &amp; Windows.

[![GPL-3.0 License](https://img.shields.io/badge/License-GPL--3.0-2563EB?style=for-the-badge&logo=gnu&logoColor=white&labelColor=000000)](./LICENSE)
[![Android APK v2.9.2-stable](https://img.shields.io/badge/Android%20APK-v2.9.2--stable-16A34A?style=for-the-badge&logo=android&logoColor=white&labelColor=000000)](https://github.com/ahmadfajarf/semestune-releases/releases/latest/download/SemesTune-v2.9.2-stable.apk)
[![Windows Installer v2.4.2](https://img.shields.io/badge/Windows%20Installer-v2.4.2-0078D4?style=for-the-badge&logo=windows11&logoColor=white&labelColor=000000)](https://github.com/ahmadfajarf/semestune-releases/releases/latest/download/SemesTune-2.4.2-x64-setup.exe)
[![Windows Portable v2.4.2](https://img.shields.io/badge/Windows%20Portable-v2.4.2-6366F1?style=for-the-badge&logo=windows11&logoColor=white&labelColor=000000)](https://github.com/ahmadfajarf/semestune-releases/releases/latest/download/SemesTune-2.4.2-portable.exe)

<br />

<img src="./assets/semestune-showcase.png" alt="SemesTune across Windows &amp; Android" width="100%" />

</div>

<div align="center">

Browse [All Releases &amp; Changelogs](https://github.com/ahmadfajarf/semestune-releases/releases)

</div>

<details>
<summary><strong>SHA-256 Checksums &amp; File Sizes</strong></summary>

<br />

| Platform | Package | Version | File Size | SHA-256 Checksum |
| :--- | :--- | :--- | :--- | :--- |
| **Android (`Android 8.0+`)** | Signed APK (`SemesTune-v2.9.2-stable.apk`) | `v2.9.2-stable` (`56`) | `6.72 MiB` (`7,047,296` bytes) | `9fdeefdaca08b347e08f9f728524f16bf8f4a62658333f9ebb4b9f0f30917d69` |
| **Windows (`x64`)** | Setup Installer (`SemesTune-2.4.2-x64-setup.exe`) | `v2.4.2` | `4.68 MiB` (`4,907,584` bytes) | `c6229b892350c3964a71d0d37e5a15bb798203d38abeb5d33adbb9267a9a128e` |
| **Windows (`x64`)** | Standalone Portable (`SemesTune-2.4.2-portable.exe`) | `v2.4.2` | `11.00 MiB` (`11,529,216` bytes) | `14377753707ba578f18bdff3c2f87c55b3d598f115411a43cf9ffb7943794673` |

Verify on Windows (PowerShell):

```powershell
Get-FileHash .\SemesTune-v2.9.2-stable.apk, .\SemesTune-2.4.2-x64-setup.exe, .\SemesTune-2.4.2-portable.exe -Algorithm SHA256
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

SemesTune is distributed as free and open software under the **GNU General Public License v3.0 (GPL-3.0)**.
You are free to use, study, share, and modify this software under the terms of the [LICENSE](./LICENSE).

> *Disclaimer: SemesTune is an independent open-distribution project and is not affiliated with, endorsed by, or officially connected to Google LLC, YouTube, or YouTube Music. All media content, metadata, artwork, and lyrics remain the property of their respective copyright holders.*

---

## Credits &amp; Acknowledgements

SemesTune gratefully acknowledges the inspiration, open-source ecosystems, and services behind these communities and platforms:

- **Metrolist**
- **BitChord**
- **OpenTune**
- **YouTube Music**
- **Google**
