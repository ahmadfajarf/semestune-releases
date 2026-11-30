<div align="center">

# Zentra Music

Minimalist, privacy-first cross-platform YouTube Music &amp; local audio player for Android &amp; Windows.

[![License: GPL-3.0](https://img.shields.io/badge/License-GPLv3-blue?style=for-the-badge&logo=gnu&logoColor=white)](./LICENSE)
[![Android v2.8.0-stable](https://img.shields.io/badge/Android-v2.8.0--stable-10B981?style=for-the-badge&logo=android&logoColor=white)](https://github.com/ahmadfajarf/zentra-releases/releases/latest/download/Zentra-v2.8.0-stable.apk)
[![Windows v2.2.2](https://img.shields.io/badge/Windows-v2.2.2-0078D4?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/ahmadfajarf/zentra-releases/releases/latest/download/Zentra-Music-2.2.2-x64-setup.exe)
[![Total Downloads](https://img.shields.io/github/downloads/ahmadfajarf/zentra-releases/total?style=for-the-badge&color=1f2937)](https://github.com/ahmadfajarf/zentra-releases/releases)

<!-- SHOWCASE_BANNER_SLOT -->

</div>

---

<div align="center">

## Direct Downloads

[![Download for Android](https://img.shields.io/badge/Download%20for%20Android-APK%20%C2%B7%20v2.8.0-10B981?style=for-the-badge&logo=android&logoColor=white)](https://github.com/ahmadfajarf/zentra-releases/releases/latest/download/Zentra-v2.8.0-stable.apk)
[![Download for Windows](https://img.shields.io/badge/Download%20for%20Windows-Installer%20%C2%B7%20v2.2.2-0078D4?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/ahmadfajarf/zentra-releases/releases/latest/download/Zentra-Music-2.2.2-x64-setup.exe)
[![Windows Portable](https://img.shields.io/badge/Windows%20Portable-v2.2.2-334155?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/ahmadfajarf/zentra-releases/releases/latest/download/Zentra-Music-2.2.2-portable.exe)
[![All Releases & Changelog](https://img.shields.io/badge/All%20Releases-Changelog-1F2937?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ahmadfajarf/zentra-releases/releases)

</div>

<details>
<summary><strong>SHA-256 Checksums &amp; File Sizes (Verify Downloads)</strong></summary>

<br />

| Platform | Package | Version | File Size | SHA-256 Checksum |
| :--- | :--- | :--- | :--- | :--- |
| **Android (`Android 8.0+`)** | Signed APK (`Zentra-v2.8.0-stable.apk`) | `v2.8.0-stable` (`47`) | `6.97 MiB` (`7,305,122` bytes) | `305fb8ab38b95d4ac4e2157c9f8db8ee0d5f7c8762b92c79b352e2a30f222837` |
| **Windows (`x64`)** | Setup Installer (`Zentra-Music-2.2.2-x64-setup.exe`) | `v2.2.2` | `5.14 MiB` (`5,392,410` bytes) | `ca91497817bcc6c9a493f1bc18a793d4b805e7b7172670baf92d6251ac2a1a19` |
| **Windows (`x64`)** | Standalone Portable (`Zentra-Music-2.2.2-portable.exe`) | `v2.2.2` | `11.27 MiB` (`11,813,888` bytes) | `6a31fdce2fda737430d64690519ed16b8fd1e4c06c270e643cebf6dd5459e906` |

Verify on Windows (PowerShell):

```powershell
Get-FileHash .\Zentra-v2.8.0-stable.apk, .\Zentra-Music-2.2.2-x64-setup.exe, .\Zentra-Music-2.2.2-portable.exe -Algorithm SHA256
```

</details>

---

## Highlights

| Capability | Description |
| :--- | :--- |
| **High-Performance Streaming &amp; Local Audio** | Ad-free music and HD music video playback alongside seamless device audio (MP3, FLAC, AAC) with a built-in 5-band equalizer, sub-bass boost, and desktop spatial audio support. |
| **Word-Synced Lyrics Pipeline** | Multi-source word-level and line-synced lyrics engine with instant in-app translation and romanization support. |
| **Privacy-First Optional Google Sync** | Optionally sign in to sync your YouTube Music playlists, liked songs, library, and personalized Home feed — or listen completely signed out. |
| **Hybrid History &amp; Listening Replay** | Chronological on-device playback log grouped by date, optional authenticated YouTube Music history tab, and yearly/monthly Replay insights. |
| **Multi-Language Support (10 Locales)** | Native localization across English, Indonesian, Malay, Japanese, Korean, Chinese, Spanish, Portuguese, French, and German. |

---

## Privacy &amp; Architecture

- **Anonymous `/player` Streaming:** Audio and video stream resolution stays completely anonymous — Google session cookies and third-party integration credentials are never attached to stream playback requests.
- **On-Device Encrypted Tokens:** Optional Google session credentials are encrypted at rest on your device using Android KeyStore AES-256-GCM and never written to plaintext preferences.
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
