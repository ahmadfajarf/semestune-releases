<div align="center">

# SemesTune

A fast, ad-free music and music video player for Android and Windows, built to keep your library private and out of the way.

[![Android v3.3.4](https://img.shields.io/badge/Android-v3.3.4-22C55E?style=flat-square&logo=android&logoColor=white&labelColor=111317)](https://github.com/ahmadfajarf/semestune-releases/releases/download/v3.3.4/SemesTune-v3.3.4-stable.apk)
[![Windows v2.8.3](https://img.shields.io/badge/Windows-v2.8.3-0078D4?style=flat-square&logo=windows11&logoColor=white&labelColor=111317)](https://github.com/ahmadfajarf/semestune-releases/releases/tag/desktop-v2.8.3)
[![License GPL-3.0](https://img.shields.io/badge/License-GPL--3.0-2563EB?style=flat-square&logo=gnu&logoColor=white&labelColor=111317)](./LICENSE)
[![Website](https://img.shields.io/badge/Website-semestune--web.pages.dev-18181B?style=flat-square&labelColor=111317)](https://semestune-web.pages.dev)

<br />

**[Website](https://semestune-web.pages.dev)** · **[Latest Releases](https://github.com/ahmadfajarf/semestune-releases/releases/latest)** · **[Changelog](https://semestune-web.pages.dev/changelog)** · **[Privacy Policy](https://semestune-web.pages.dev/privacy)**

<br />

<img src="./assets/semestune-showcase.png" alt="SemesTune player, synced lyrics, and artist screens on Android" width="100%" />

</div>

---

## Download

| Platform | Version | Download |
| :--- | :--- | :--- |
| **Android** (`8.0+`) | `v3.3.4` (`77`) | **[Download APK (9.46 MB)](https://github.com/ahmadfajarf/semestune-releases/releases/download/v3.3.4/SemesTune-v3.3.4-stable.apk)** (`SemesTune-v3.3.4-stable.apk`) |
| **Windows** (`10/11 x64`) | `v2.8.3` | **[Portable .exe (13.29 MB)](https://github.com/ahmadfajarf/semestune-releases/releases/download/desktop-v2.8.3/SemesTune-2.8.3-portable.exe)** · **[Setup Installer (5.57 MB)](https://github.com/ahmadfajarf/semestune-releases/releases/download/desktop-v2.8.3/SemesTune-2.8.3-x64-setup.exe)** |

<details>
<summary><strong>SHA-256 Checksums &amp; Verification</strong></summary>

<br />

| File | Version | Exact Size | SHA-256 Checksum |
| :--- | :--- | :--- | :--- |
| `SemesTune-v3.3.4-stable.apk` | `v3.3.4` (`77`) | `9,916,689` bytes (`9.46 MiB`) | `8BAA31AAC305B2D0ECB972AB84AB8A85ABDB436A924701EA0824478B5E891F2F` |
| `SemesTune-2.8.3-portable.exe` | `v2.8.3` | `13,932,544` bytes (`13.29 MiB`) | `F78C173D4F7DCE1FD6C2C715D22447AAF611EDDE914631825C76DDF5585833C2` |
| `SemesTune-2.8.3-x64-setup.exe` | `v2.8.3` | `5,843,053` bytes (`5.57 MiB`) | `882107F01C0D40369837C90EA167C6134C77F37B93DAF6A70DC647A0EA2C43D0` |

Verify downloaded files on Windows (PowerShell):

```powershell
Get-FileHash .\SemesTune-v3.3.4-stable.apk, .\SemesTune-2.8.3-portable.exe, .\SemesTune-2.8.3-x64-setup.exe -Algorithm SHA256
```

</details>

---

## What Makes SemesTune Nice to Use

- **Audio & MV switching with synced lyrics:** Switch between studio audio and official music videos while keeping your timestamp, with word-synced lyrics from 14 providers (including NetEase and Genius), translation, and romanization.
- **Lightweight & battery-friendly:** Built natively in Kotlin + Jetpack Compose (~9.5 MB APK) and Rust + Tauri (~5.6 MB Setup / ~13.3 MB Portable), with adaptive LTPO refresh, native QuickJS, and idle throttling.
- **Optional E2EE SemesTune Connect:** Pair your phone and PC over local Wi-Fi for remote playback control and 1-tap handoff (`P-256` + `AES-256-GCM`, 6-digit SAS verification, zero-permission QR pairing).
- **Local-first library + private Google Drive backup:** Works with zero account and zero telemetry. If you opt in under `Library > Backup`, backups go only to your private hidden `appDataFolder` (`drive.appdata` scope only; never accesses other Drive files or uploads passwords/cookies).
- **10 languages & offline downloads:** Full localization across English, Indonesian, Malay, Japanese, Korean, Chinese, Spanish, Portuguese, French, and German, plus offline listening and Dynamic Island controls on Windows.

---

## Quick Start & Install Tips

### Android
1. Download `SemesTune-v3.3.4-stable.apk` from the table above.
2. If prompted, allow **Install unknown apps** for your browser or file manager.
3. Tap **Install** and open SemesTune. No account is needed to start listening.

### Windows (`10/11 x64`)
1. Choose **Portable `.exe`** to run straight from any folder with no install, or **Setup Installer** if you want Start Menu shortcuts.
2. Because this is an unsigned open-source build, Windows SmartScreen may show a warning on first launch. Click **More info**, then **Run anyway**.

---

## Privacy, License & Credits

SemesTune resolves audio and video streams anonymously (session cookies and tokens are never attached to playback requests), stores optional credentials in platform-encrypted local storage (`Android KeyStore AES-256-GCM` on Android, OS-protected local storage on Windows), and includes zero ads or analytics. Read the full [Privacy Policy](https://semestune-web.pages.dev/privacy) for details on Google Drive `appDataFolder` backup and Google API Limited Use compliance.

Licensed under the **GNU General Public License v3.0 (GPL-3.0)**. See [LICENSE](./LICENSE) for details.

> *SemesTune is an independent open-source project and is not affiliated with, endorsed by, or connected to Google LLC, YouTube, or YouTube Music. All media content, metadata, artwork, and lyrics belong to their respective copyright holders.*

Credits & inspiration: **[Metrolist](https://github.com/metrolistgroup/metrolist)** · **[BitChord](https://github.com/kushagrasinghx/BitChord)** · **[OpenTune](https://github.com/justshivv/Opentune)** · **[Mochy](https://github.com/realidkroo/Mochy-Music)**
