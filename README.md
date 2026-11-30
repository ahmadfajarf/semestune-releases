<div align="center">

# Zentra Music

Minimalist, privacy-first cross-platform music, music video, local audio &amp; live radio player for Android &amp; Windows.

[![GPL-3.0 License](https://img.shields.io/badge/License-GPL--3.0-2563EB?style=for-the-badge&logo=gnu&logoColor=white)](./LICENSE)
[![Latest Release](https://img.shields.io/github/v/release/ahmadfajarf/zentra-releases?style=for-the-badge&label=Latest%20Release&color=7C3AED)](https://github.com/ahmadfajarf/zentra-releases/releases/latest)
[![Total Downloads](https://img.shields.io/github/downloads/ahmadfajarf/zentra-releases/total?style=for-the-badge&label=Total%20Downloads&color=10B981)](https://github.com/ahmadfajarf/zentra-releases/releases)

<br />

<img src="./assets/zentra-showcase.png" alt="Zentra Music across Windows &amp; Android" width="100%" />

</div>

---

<div align="center">

## Direct Downloads

[![Android APK v2.8.1-stable](https://img.shields.io/badge/Android%20APK-v2.8.1--stable-16A34A?style=for-the-badge&logo=android&logoColor=white)](https://github.com/ahmadfajarf/zentra-releases/releases/latest/download/Zentra-v2.8.1-stable.apk)
[![Windows Installer v2.3.0](https://img.shields.io/badge/Windows%20Installer-v2.3.0-0078D4?style=for-the-badge&logo=windows11&logoColor=white)](https://github.com/ahmadfajarf/zentra-releases/releases/latest/download/Zentra-Music-2.3.0-x64-setup.exe)
[![Windows Portable v2.3.0](https://img.shields.io/badge/Windows%20Portable-v2.3.0-6366F1?style=for-the-badge&logo=windows11&logoColor=white)](https://github.com/ahmadfajarf/zentra-releases/releases/latest/download/Zentra-Music-2.3.0-portable.exe)

Browse [All Releases &amp; Changelogs](https://github.com/ahmadfajarf/zentra-releases/releases)

</div>

<details>
<summary><strong>SHA-256 Checksums &amp; File Sizes</strong></summary>

<br />

| Platform | Package | Version | File Size | SHA-256 Checksum |
| :--- | :--- | :--- | :--- | :--- |
| **Android (`Android 8.0+`)** | Signed APK (`Zentra-v2.8.1-stable.apk`) | `v2.8.1-stable` (`48`) | `7.05 MiB` (`7,394,954` bytes) | `0c369413dd6bf376ddd108d6dafc0f6df112cb19c5efde4c6ae8d412590c21b7` |
| **Windows (`x64`)** | Setup Installer (`Zentra-Music-2.3.0-x64-setup.exe`) | `v2.3.0` | `5.26 MiB` (`5,514,263` bytes) | `2138e835a2d9463a143145c6eac2ff37eb066e07c1a9204a443e599caf7b74e8` |
| **Windows (`x64`)** | Standalone Portable (`Zentra-Music-2.3.0-portable.exe`) | `v2.3.0` | `11.61 MiB` (`12,171,776` bytes) | `e1c854534d5a10a9f74544a973bd500d9e9c2f095c36723c7c48538eefebc577` |

Verify on Windows (PowerShell):

```powershell
Get-FileHash .\Zentra-v2.8.1-stable.apk, .\Zentra-Music-2.3.0-x64-setup.exe, .\Zentra-Music-2.3.0-portable.exe -Algorithm SHA256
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
