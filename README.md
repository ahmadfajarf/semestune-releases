<div align="center">

# SemesTune

Minimalist, privacy-first cross-platform music, music video &amp; local audio player for Android &amp; Windows.

[![GPL-3.0 License](https://img.shields.io/badge/License-GPL--3.0-2563EB?style=for-the-badge&logo=gnu&logoColor=white&labelColor=000000)](./LICENSE)
[![Android APK v3.2.2](https://img.shields.io/badge/Android%20APK-v3.2.2-16A34A?style=for-the-badge&logo=android&logoColor=white&labelColor=000000)](https://github.com/ahmadfajarf/semestune-releases/releases/download/v3.2.2/SemesTune-v3.2.2-stable.apk)
[![Windows Installer v2.7.0](https://img.shields.io/badge/Windows%20Installer-v2.7.0-0078D4?style=for-the-badge&logo=windows11&logoColor=white&labelColor=000000)](https://github.com/ahmadfajarf/semestune-releases/releases/download/desktop-v2.7.0/SemesTune-2.7.0-x64-setup.exe)
[![Windows Portable v2.7.0](https://img.shields.io/badge/Windows%20Portable-v2.7.0-6366F1?style=for-the-badge&logo=windows11&logoColor=white&labelColor=000000)](https://github.com/ahmadfajarf/semestune-releases/releases/download/desktop-v2.7.0/SemesTune-2.7.0-portable.exe)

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
| **Android (`Android 8.0+`)** | Signed APK (`SemesTune-v3.2.2-stable.apk`) | `v3.2.2` (`72`) | `8.88 MiB` (`9,309,561` bytes) | `8E822ED9CC245FFBE4F68B606FDFE5C0AEF841F9A940E74A299F502A37CAFB31` |
| **Windows (`x64`)** | Setup Installer (`SemesTune-2.7.0-x64-setup.exe`) | `v2.7.0` | `5.22 MiB` (`5,472,162` bytes) | `fd3777dd0f914ae58b56865127885ca71693df3326622768736dae0acb883e3e` |
| **Windows (`x64`)** | Standalone Portable (`SemesTune-2.7.0-portable.exe`) | `v2.7.0` | `12.28 MiB` (`12,876,800` bytes) | `4e17e8df2732e0cab898d7665d1804940b0fb4b903106ac43f4a9d9cd6793a20` |

Verify on Windows (PowerShell):

```powershell
Get-FileHash .\SemesTune-v3.2.2-stable.apk, .\SemesTune-2.7.0-x64-setup.exe, .\SemesTune-2.7.0-portable.exe -Algorithm SHA256
```

</details>

---

## Highlights

| Capability | Description |
| :--- | :--- |
| **Consistent Audio &amp; Silent AI Filter** | Ad-free music, HD music videos, and local audio (MP3, FLAC, AAC) with studio-quality priority streaming, upgraded loudness normalization with stereo peak protection, 5-band EQ, customizable reverb (8 presets + sliders), and automatic background filtering of AI-generated spam tracks. |
| **Unified Dynamic Themes &amp; Editorial Views** | Colors automatically adapt to every visited Artist, Album, and Playlist with full-bleed ambient headers, cohesive dark surfaces, individually clickable multi-artist links, dynamic Similar Artists, and full custom Artist shelf routing (`Live Sessions`, `Curated by ...`, `Appearances`). |
| **Word-Synced Lyrics &amp; Share Studio** | Expanded multi-source word-level and line-synced lyrics prioritized for faster matches, unified in-app translation &amp; romanization, and shareable `9:16` Full Story and Compact lyrics posters. |
| **Desktop Dynamic Island (Windows) &amp; Media Controls** | Native top-screen Dynamic Island overlay on Windows with live word-by-word lyrics and hover playback controls, paired with a smooth high-contrast Android media notification. |
| **Auto-Curated Library, Replay 2.0 &amp; Backup v2** | Albums and Artists auto-curate from your listening, `Autoplay` toggle lives right inside the Up Next queue, Replay 2.0 Stories &amp; `9:16` Recap posters, and single-file cross-platform Backup &amp; Restore v2 across Playlists, Liked Songs, Downloads, History, and Replay. |
| **Privacy-First Integrations &amp; 10 Languages** | Optionally connect YouTube Music, Spotify (read-only), or Apple Music, or listen signed out, with full localization across 10 languages. |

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
