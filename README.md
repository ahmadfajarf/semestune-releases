<div align="center">

# SemesTune

Minimalist, privacy-first cross-platform music, music video, local audio &amp; live radio player for Android &amp; Windows.

[![GPL-3.0 License](https://img.shields.io/badge/License-GPL--3.0-2563EB?style=for-the-badge&logo=gnu&logoColor=white&labelColor=000000)](./LICENSE)
[![Android APK v2.9.8-stable](https://img.shields.io/badge/Android%20APK-v2.9.8--stable-16A34A?style=for-the-badge&logo=android&logoColor=white&labelColor=000000)](https://github.com/ahmadfajarf/semestune-releases/releases/latest/download/SemesTune-v2.9.8-stable.apk)
[![Windows Installer v2.4.8](https://img.shields.io/badge/Windows%20Installer-v2.4.8-0078D4?style=for-the-badge&logo=windows11&logoColor=white&labelColor=000000)](https://github.com/ahmadfajarf/semestune-releases/releases/latest/download/SemesTune-2.4.8-x64-setup.exe)
[![Windows Portable v2.4.8](https://img.shields.io/badge/Windows%20Portable-v2.4.8-6366F1?style=for-the-badge&logo=windows11&logoColor=white&labelColor=000000)](https://github.com/ahmadfajarf/semestune-releases/releases/latest/download/SemesTune-2.4.8-portable.exe)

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
| **Android (`Android 8.0+`)** | Signed APK (`SemesTune-v2.9.8-stable.apk`) | `v2.9.8-stable` (`62`) | `7.24 MiB` (`7,586,614` bytes) | `dc240fe24e11ab59ff5eda9a1ef09093c905fca24a1f961f1e93d5a31f5a9307` |
| **Windows (`x64`)** | Setup Installer (`SemesTune-2.4.8-x64-setup.exe`) | `v2.4.8` | `5.13 MiB` (`5,374,770` bytes) | `ba65e0483f50c6c26c4c5fef1b85839de9b7190a84d85df4a874c98ce034073b` |
| **Windows (`x64`)** | Standalone Portable (`SemesTune-2.4.8-portable.exe`) | `v2.4.8` | `11.96 MiB` (`12,544,000` bytes) | `a33c8ff52a1e3f0adbc118b9370f4f84ba3c2df1e140a5163a9a3e28d55a6928` |

Verify on Windows (PowerShell):

```powershell
Get-FileHash .\SemesTune-v2.9.8-stable.apk, .\SemesTune-2.4.8-x64-setup.exe, .\SemesTune-2.4.8-portable.exe -Algorithm SHA256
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

SemesTune gratefully acknowledges the inspiration and open-source ecosystems behind these projects:

- **[Metrolist](https://github.com/metrolistgroup/metrolist)**
- **[BitChord](https://github.com/kushagrasinghx/BitChord)**
- **[OpenTune](https://github.com/justshivv/Opentune)**
