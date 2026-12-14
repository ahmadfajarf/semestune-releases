<div align="center">

# SemesTune

Minimalist, privacy-first cross-platform music, music video &amp; local audio player for Android &amp; Windows.

[![GPL-3.0 License](https://img.shields.io/badge/License-GPL--3.0-2563EB?style=for-the-badge&logo=gnu&logoColor=white&labelColor=000000)](./LICENSE)
[![Android APK v3.1.1](https://img.shields.io/badge/Android%20APK-v3.1.1-16A34A?style=for-the-badge&logo=android&logoColor=white&labelColor=000000)](https://github.com/ahmadfajarf/semestune-releases/releases/download/v3.1.1/SemesTune-v3.1.1-stable.apk)
[![Windows Installer v2.6.0](https://img.shields.io/badge/Windows%20Installer-v2.6.0-0078D4?style=for-the-badge&logo=windows11&logoColor=white&labelColor=000000)](https://github.com/ahmadfajarf/semestune-releases/releases/download/desktop-v2.6.0/SemesTune-2.6.0-x64-setup.exe)
[![Windows Portable v2.6.0](https://img.shields.io/badge/Windows%20Portable-v2.6.0-6366F1?style=for-the-badge&logo=windows11&logoColor=white&labelColor=000000)](https://github.com/ahmadfajarf/semestune-releases/releases/download/desktop-v2.6.0/SemesTune-2.6.0-portable.exe)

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
| **Android (`Android 8.0+`)** | Signed APK (`SemesTune-v3.1.1-stable.apk`) | `v3.1.1` (`70`) | `8.81 MiB` (`9,234,546` bytes) | `8222d2db70076509e3978a5cf69c9c8c91229e69ee8a168fa52036844633d511` |
| **Windows (`x64`)** | Setup Installer (`SemesTune-2.6.0-x64-setup.exe`) | `v2.6.0` | `5.17 MiB` (`5,421,108` bytes) | `aec8b5be2c7cc2d8d8559fd84372d657a3d74e8280d5df5cff905e6ccd1c8480` |
| **Windows (`x64`)** | Standalone Portable (`SemesTune-2.6.0-portable.exe`) | `v2.6.0` | `12.15 MiB` (`12,741,120` bytes) | `5717496b8f14f5ccde218dc41e142f81639c6ace962d9cf411c4387c8613f695` |

Verify on Windows (PowerShell):

```powershell
Get-FileHash .\SemesTune-v3.1.1-stable.apk, .\SemesTune-2.6.0-x64-setup.exe, .\SemesTune-2.6.0-portable.exe -Algorithm SHA256
```

</details>

---

## Highlights

| Capability | Description |
| :--- | :--- |
| **High-Performance Streaming &amp; Audio Studio** | Ad-free music, HD music videos, and local audio (MP3, FLAC, AAC) powered by a 10-track sliding conveyor queue, built-in 5-band equalizer, Stereo Freeverb reverb (8 presets + 5 live sliders), sub-bass boost, and real-time loudness normalization. |
| **Word-Synced Lyrics &amp; Share Studio** | 12-source word-level and line-synced lyrics pipeline (including SimpMusic &amp; Paxsenix) with unified in-app translation &amp; romanization, plus shareable `9:16` Full Story and Compact lyrics posters. |
| **Desktop Dynamic Island (Windows)** | Native top-bezel flush Dynamic Island overlay with liquid-spring morphing, click-through canvas ergonomics, auto-fit track pill, live buoyant word-by-word karaoke, and full playback controls. |
| **Replay 2.0 &amp; Hybrid History** | Editorial Glass Foil hero cards, 5-slide Cinematic Stories, unified leaderboards &amp; Listening Pattern Bento, `9:16` Recap Posters with Sound DNA, plus chronological device &amp; optional YTM playback history (including MV support). |
| **Privacy-First Integrations &amp; Import Hub** | Optionally connect YouTube Music, Spotify (read-only), or Apple Music — or import public playlists via link and listen completely signed out. |
| **Multi-Language Support (10 Locales)** | Native localization across English, Indonesian, Malay, Japanese, Korean, Chinese, Spanish, Portuguese, French, and German. |

---

## Privacy &amp; Architecture

- **Anonymous `/player` Streaming:** Audio and video stream resolution stays completely anonymous — session cookies and integration tokens are never attached to stream playback requests.
- **On-Device Encrypted Tokens:** Optional Google session credentials and integration tokens are encrypted at rest on-device using **Android KeyStore AES-256-GCM** (Android) and **local OS-protected encrypted vaults** (Windows Desktop) — never written to plaintext preferences.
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
- **[Mochy](https://github.com/realidkroo/Mochy-Music)**
