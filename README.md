<div align="center">

# SemesTune

Minimalist, privacy-first cross-platform music, music video &amp; local audio player for Android &amp; Windows.

[![GPL-3.0 License](https://img.shields.io/badge/License-GPL--3.0-2563EB?style=for-the-badge&logo=gnu&logoColor=white&labelColor=000000)](./LICENSE)
[![Android APK v3.3.1](https://img.shields.io/badge/Android%20APK-v3.3.1-16A34A?style=for-the-badge&logo=android&logoColor=white&labelColor=000000)](https://github.com/ahmadfajarf/semestune-releases/releases/download/v3.3.1/SemesTune-v3.3.1-stable.apk)
[![Windows Installer v2.8.1](https://img.shields.io/badge/Windows%20Installer-v2.8.1-0078D4?style=for-the-badge&logo=windows11&logoColor=white&labelColor=000000)](https://github.com/ahmadfajarf/semestune-releases/releases/download/desktop-v2.8.1/SemesTune-2.8.1-x64-setup.exe)
[![Windows Portable v2.8.1](https://img.shields.io/badge/Windows%20Portable-v2.8.1-6366F1?style=for-the-badge&logo=windows11&logoColor=white&labelColor=000000)](https://github.com/ahmadfajarf/semestune-releases/releases/download/desktop-v2.8.1/SemesTune-2.8.1-portable.exe)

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
| **Android (`Android 8.0+`)** | Signed APK (`SemesTune-v3.3.1-stable.apk`) | `v3.3.1` (`74`) | `8.89 MiB` (`9,326,109` bytes) | `691FE01C456D98C6BB096D8D20B4797B7F8B2960C7260E46E117E90AE2520227` |
| **Windows (`x64`)** | Setup Installer (`SemesTune-2.8.1-x64-setup.exe`) | `v2.8.1` | `5.23 MiB` (`5,489,268` bytes) | `43967D17CF14437346769C7CFDC49D65546FFFC90D415560DAF436F7C1E548E1` |
| **Windows (`x64`)** | Standalone Portable (`SemesTune-2.8.1-portable.exe`) | `v2.8.1` | `12.33 MiB` (`12,930,560` bytes) | `EBBFBF6AB851D33E95D24ADBA0E27754A8E552672670000701E30C8961ABC830` |

Verify on Windows (PowerShell):

```powershell
Get-FileHash .\SemesTune-v3.3.1-stable.apk, .\SemesTune-2.8.1-x64-setup.exe, .\SemesTune-2.8.1-portable.exe -Algorithm SHA256
```

</details>

---

## Highlights

| Capability | Description |
| :--- | :--- |
| **Animated Album Covers &amp; Visual Stage** | Smooth, zero-flash moving album artwork in Full Player &amp; Fullscreen Stage with instant local loop caching, automatic pause/battery-aware behavior, and clean Settings controls (`Off / Wi-Fi Only / Always` on Android). |
| **Solid Playback, Live Loudness &amp; Crisper Streaming** | Seamless ad-free music, HD videos, and local audio (MP3, FLAC, AAC) with responsive live Loudness Normalization toggling across headphones/Bluetooth/desktop, full-punch opt-in default dynamics, clearer High &amp; Medium audio quality priority, 5-band EQ, 8-preset reverb, and silent background filtering of AI-generated spam tracks. |
| **Unified Dynamic Themes &amp; Editorial Views** | Colors automatically adapt to every visited Artist, Album, and Playlist with full-bleed ambient headers, cohesive dark surfaces, individually clickable multi-artist links, clean Artist New Releases &amp; Similar Artists rows, and full custom Artist shelf routing (`Live Sessions`, `Curated by ...`, `Appearances`). |
| **Word-Synced Lyrics &amp; Share Studio** | Expanded multi-source word-level and line-synced lyrics prioritized for faster matches, unified in-app translation &amp; romanization, and shareable `9:16` Full Story and Compact lyrics posters. |
| **Desktop Dynamic Island (Windows) &amp; Media Controls** | Native top-screen Dynamic Island overlay on Windows with live word-by-word lyrics and hover playback controls, paired with a smooth high-contrast Android media notification and uncluttered player bar. |
| **Auto-Curated Library, Replay 2.0 &amp; Backup v2** | Albums and featuring Artists auto-curate with real artist profile portraits, `Autoplay` sits right inside Up Next, Replay 2.0 Stories &amp; `9:16` Recap posters, and single-file cross-platform Backup &amp; Restore v2 across Playlists, Liked Songs, Downloads, History, and Replay. |
| **Privacy-First Integrations &amp; 10 Languages** | Optionally connect YouTube Music, Spotify (read-only), or external music libraries, or listen signed out, with full localization across 10 languages. |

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
