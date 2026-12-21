<div align="center">

# SemesTune

Minimalist, privacy-first cross-platform music, music video &amp; local audio player for Android &amp; Windows.

[![GPL-3.0 License](https://img.shields.io/badge/License-GPL--3.0-2563EB?style=for-the-badge&logo=gnu&logoColor=white&labelColor=000000)](./LICENSE)
[![Android APK v3.3.4](https://img.shields.io/badge/Android%20APK-v3.3.4-16A34A?style=for-the-badge&logo=android&logoColor=white&labelColor=000000)](https://github.com/ahmadfajarf/semestune-releases/releases/download/v3.3.4/SemesTune-v3.3.4-stable.apk)
[![Windows Installer v2.8.3](https://img.shields.io/badge/Windows%20Installer-v2.8.3-0078D4?style=for-the-badge&logo=windows11&logoColor=white&labelColor=000000)](https://github.com/ahmadfajarf/semestune-releases/releases/download/desktop-v2.8.3/SemesTune-2.8.3-x64-setup.exe)
[![Windows Portable v2.8.3](https://img.shields.io/badge/Windows%20Portable-v2.8.3-6366F1?style=for-the-badge&logo=windows11&logoColor=white&labelColor=000000)](https://github.com/ahmadfajarf/semestune-releases/releases/download/desktop-v2.8.3/SemesTune-2.8.3-portable.exe)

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
| **Android (`Android 8.0+`)** | Signed APK (`SemesTune-v3.3.4-stable.apk`) | `v3.3.4` (`77`) | `9.46 MiB` (`9,916,689` bytes) | `8BAA31AAC305B2D0ECB972AB84AB8A85ABDB436A924701EA0824478B5E891F2F` |
| **Windows (`x64`)** | Setup Installer (`SemesTune-2.8.3-x64-setup.exe`) | `v2.8.3` | `5.57 MiB` (`5,843,053` bytes) | `882107F01C0D40369837C90EA167C6134C77F37B93DAF6A70DC647A0EA2C43D0` |
| **Windows (`x64`)** | Standalone Portable (`SemesTune-2.8.3-portable.exe`) | `v2.8.3` | `13.29 MiB` (`13,932,544` bytes) | `F78C173D4F7DCE1FD6C2C715D22447AAF611EDDE914631825C76DDF5585833C2` |

Verify on Windows (PowerShell):

```powershell
Get-FileHash .\SemesTune-v3.3.4-stable.apk, .\SemesTune-2.8.3-x64-setup.exe, .\SemesTune-2.8.3-portable.exe -Algorithm SHA256
```

</details>

---

## Highlights

| Capability | Description |
| :--- | :--- |
| **SemesTune Connect (E2EE Local Wi-Fi)** | End-to-end encrypted (`P-256` + `AES-256-GCM`) local Wi-Fi remote control &amp; 1-tap playback handoff between Android and Windows Desktop with 6-digit SAS verification, zero-permission QR pairing, and clean unpair signaling. |
| **Google Drive Auto-Backup (`appDataFolder`)** | Optional cross-device library backup &amp; restore (`Library → Backup`, `Off / Daily / Weekly / Monthly`) stored privately in Google Drive's hidden `appDataFolder` (`drive.appdata` scope only — never accesses other Drive files). |
| **Animated Album Covers &amp; Visual Stage** | Smooth, zero-flash moving album artwork in Full Player &amp; Fullscreen Stage with instant local loop caching, automatic pause/battery-aware behavior, and clean Settings controls (`Off / Wi-Fi Only / Always` on Android). |
| **Solid Playback, Seamless Audio/MV Switching &amp; Crisper Streaming** | Faster Up Next queue lookahead, uncropped Music Video framing, reliable Recents swipe-kill playback stop on Android, timestamp-synced Audio-to-MV switching, opt-in Loudness Normalization, 5-band EQ, and 8-preset reverb. |
| **Dynamic Guest Home, Explore &amp; Editorial Views** | Dynamic Guest Home discovery, full-width responsive feeds, smooth high-refresh scrolling across Search &amp; Explore, adaptive colors for Artist/Album/Playlist views, and individually clickable multi-artist links. |
| **Word-Synced Lyrics (14 Providers) &amp; Share Studio** | 14 lyrics providers including **NetEase** and **Genius**, default-on Romanized lyrics with instant Latin track bypass, sharper word-by-word sync, clean static MV lyrics, unified translation, and shareable `9:16` lyrics posters. |
| **Desktop Dynamic Island (Windows) &amp; Media Controls** | Seamless auto-minimize top-screen Dynamic Island notch on Windows with dynamic-width synced lyrics and hover controls, dead-center `PlayerBar` with vertical volume popover, and instant startup. |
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
