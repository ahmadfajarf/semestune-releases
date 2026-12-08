<div align="center">

# SemesTune

Minimalist, privacy-first cross-platform music, music video &amp; local audio player for Android &amp; Windows.

[![GPL-3.0 License](https://img.shields.io/badge/License-GPL--3.0-2563EB?style=for-the-badge&logo=gnu&logoColor=white&labelColor=000000)](./LICENSE)
[![Android APK v3.0.2-stable](https://img.shields.io/badge/Android%20APK-v3.0.2--stable-16A34A?style=for-the-badge&logo=android&logoColor=white&labelColor=000000)](https://github.com/ahmadfajarf/semestune-releases/releases/download/v3.0.2-stable/SemesTune-v3.0.2-stable.apk)
[![Windows Installer v2.5.2](https://img.shields.io/badge/Windows%20Installer-v2.5.2-0078D4?style=for-the-badge&logo=windows11&logoColor=white&labelColor=000000)](https://github.com/ahmadfajarf/semestune-releases/releases/download/desktop-v2.5.2/SemesTune-2.5.2-x64-setup.exe)
[![Windows Portable v2.5.2](https://img.shields.io/badge/Windows%20Portable-v2.5.2-6366F1?style=for-the-badge&logo=windows11&logoColor=white&labelColor=000000)](https://github.com/ahmadfajarf/semestune-releases/releases/download/desktop-v2.5.2/SemesTune-2.5.2-portable.exe)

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
| **Android (`Android 8.0+`)** | Signed APK (`SemesTune-v3.0.2-stable.apk`) | `v3.0.2-stable` (`66`) | `7.36 MiB` (`7,718,457` bytes) | `6c40b6c6ed75b2f2829d90d0be070dc9768236f8d61271e16d3ed5fad9eb4973` |
| **Windows (`x64`)** | Setup Installer (`SemesTune-2.5.2-x64-setup.exe`) | `v2.5.2` | `5.10 MiB` (`5,345,158` bytes) | `4ec033c468204dcca54a9da43300d3a9570e25be360fcba2104330ce7465ea2c` |
| **Windows (`x64`)** | Standalone Portable (`SemesTune-2.5.2-portable.exe`) | `v2.5.2` | `11.95 MiB` (`12,533,248` bytes) | `b902d1a235cd58da7e4b32156f26c0e85ccf3e77c98aca66915a7175ee74b85c` |

Verify on Windows (PowerShell):

```powershell
Get-FileHash .\SemesTune-v3.0.2-stable.apk, .\SemesTune-2.5.2-x64-setup.exe, .\SemesTune-2.5.2-portable.exe -Algorithm SHA256
```

</details>

---

## Highlights

| Capability | Description |
| :--- | :--- |
| **High-Performance Streaming &amp; Local Audio** | Ad-free music, HD music videos, and local device audio (MP3, FLAC, AAC) with built-in 5-band equalizer, sub-bass boost, and spatial audio support. |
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
