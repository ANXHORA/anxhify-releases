<div align="center">

<img src="Logo.png" alt="ANXHIFY" width="140" />

# ANXHIFY RELEASES

<a href="https://github.com/ANXHORA/anxhify-releases/releases/latest">
  <img src="https://readme-typing-svg.demolab.com?font=Plus+Jakarta+Sans&weight=800&size=26&pause=1200&color=C6FF4D&center=true&vCenter=true&width=640&lines=Every+ANXHIFY+build+lands+here.;Download%2C+verify%2C+install.;Updates+arrive+inside+the+app.;Free+%26+open+source." alt="ANXHIFY Releases" />
</a>

<p>
  <a href="https://github.com/ANXHORA/anxhify-releases/releases/latest"><img src="https://img.shields.io/github/v/release/ANXHORA/anxhify-releases?style=for-the-badge&label=latest&labelColor=0d1117&color=C6FF4D" alt="Latest release"></a>
  <a href="https://github.com/ANXHORA/anxhify-releases/releases"><img src="https://img.shields.io/github/downloads/ANXHORA/anxhify-releases/total?style=for-the-badge&label=downloads&labelColor=0d1117" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/license-GPL--3.0-C6FF4D?style=for-the-badge&labelColor=0d1117" alt="License">
</p>

<p>
  <a href="https://web.anxhify.anxhora.shop"><img src="https://img.shields.io/badge/DOWNLOAD%20SITE-web.anxhify.anxhora.shop-0d1117?style=for-the-badge" alt="Download site"></a>
  <a href="https://open.anxhify.anxhora.shop"><img src="https://img.shields.io/badge/LISTEN-open.anxhify.anxhora.shop-C6FF4D?style=for-the-badge&labelColor=0d1117" alt="Listen in browser"></a>
  <a href="https://github.com/ANXHORA/anxhify-releases/issues"><img src="https://img.shields.io/badge/ISSUES-report%20a%20problem-0d1117?style=for-the-badge&logo=github" alt="Issues"></a>
</p>

</div>

---

## ⬇️ Download the latest

**[➡️ Releases — Latest](https://github.com/ANXHORA/anxhify-releases/releases/latest)** · current version **v3.3.2**

| Build | File | Size | Pick it if… |
|---|---|---|---|
| 🟢 **Recommended** · arm64 | [`ANXHIFY-v3.3.2-arm64-v8a.apk`](https://github.com/ANXHORA/anxhify-releases/releases/download/v3.3.2/ANXHIFY-v3.3.2-arm64-v8a.apk) | 48.1 MB | almost every phone made since ~2016 |
| Universal | [`ANXHIFY-v3.3.2.apk`](https://github.com/ANXHORA/anxhify-releases/releases/download/v3.3.2/ANXHIFY-v3.3.2.apk) | 86.4 MB | you are not sure — works on every phone |
| 32-bit | [`ANXHIFY-v3.3.2-armeabi-v7a.apk`](https://github.com/ANXHORA/anxhify-releases/releases/download/v3.3.2/ANXHIFY-v3.3.2-armeabi-v7a.apk) | 41.9 MB | older or budget 32-bit phones |
| Emulator / x86 | [`ANXHIFY-v3.3.2-x86_64.apk`](https://github.com/ANXHORA/anxhify-releases/releases/download/v3.3.2/ANXHIFY-v3.3.2-x86_64.apk) | 50.5 MB | emulators and x86 tablets |

Every release also carries **`latest.json`** (the manifest the in-app updater reads) and **`changelog.json`** (the notes the app shows).

| | |
|---|---|
| Package | `com.anxhora.anxhify` |
| Version | 3.3.2 (version code 30302) |
| Requires | Android 8.0 (API 26) or newer |
| Signing | APK Signature Scheme v2 |

> 📺 **Android TV** — the TV build is not part of v3.3.2; it ships with the next release. On a TV, sign-in is approved from a phone at **[id.anxhora.shop/mytv](https://id.anxhora.shop/mytv)**.

---

## 📲 Install on a phone

1. **Download** the file above on the device.
2. **Open it.** Android asks once to allow installs from this source — allow it. That permission is also what lets ANXHIFY install its own updates later.
3. **Tap Install.** Done — your library and settings are kept when installing over an older ANXHIFY.

---

## 🔐 Verify before installing

Each release lists the SHA-256 of every artefact in its notes, and the same hashes live in `latest.json`.

```bash
sha256sum ANXHIFY-v3.3.2-arm64-v8a.apk        # Linux / macOS
certutil -hashfile ANXHIFY-v3.3.2-arm64-v8a.apk SHA256   # Windows
```

The value must match the one on the release page **exactly**.

---

## 🔄 Updates arrive inside the app

**Settings → System update.** One tap downloads the build and hands it to the Android installer — no browser involved.

- The updater reads **this repository only**: it fetches `latest.json` from the newest release and downloads the APK that matches the device (architecture, phone or TV). An update can never move you to the wrong build.
- The updater refuses files whose SHA-256 does not match the manifest.

### Why the signing key matters

Android only updates an app in place when the new build is signed with the **same key**. ANXHIFY releases are signed with:

```
SHA-256  17A94774FB1AC915723A3DC69E87F6245A4408AB6553BD63D612AD4E70B31994
```

Builds **before 3.0.0** used a different key: Android rejects the update with `INSTALL_FAILED_UPDATE_INCOMPATIBLE`, and no in-app step can work around it. Uninstall once, then install the current build fresh.

---

## 📦 Releases live here — and only here

| Where | What it is | Release channel? |
|---|---|---|
| **`ANXHORA/anxhify-releases`** ← you are here | APKs, `latest.json`, `changelog.json` | ✅ **the only one** |
| [ANXHORA/OPEN-ANXHIFY](https://github.com/ANXHORA/OPEN-ANXHIFY) | Source of the web player + desktop shell | ❌ source only |
| [web.anxhify.anxhora.shop](https://web.anxhify.anxhora.shop) | Download page that links back to these releases | ❌ links here |
| [open.anxhify.anxhora.shop](https://open.anxhify.anxhora.shop) | The web player — listen in any browser | ❌ runs the web app |

Nothing is ever published on another repository or host. If a build is not on this page, it is not an ANXHIFY release.

---

## 🗂 Version history

| Version | Published | Highlights |
|---|---|---|
| **v3.3.2** | 2026-12-29 | **Latest.** Rebuilt engine, fully ANXHIFY-branded · ANXHORA ID sign-in with Google via `id.anxhora.shop` · intro animation · lyrics translation defaults to English (language selectable) · title-by-title fixes · ABI splits · re-signed with the original key so it installs over 3.3.1 |
| v3.3.1 | 2026-12-16 | Sharing fixed · video button always present · fullscreen video fills the screen · correct video formats per device · Jam invites ask first · CONNECT device discovery fixed |
| v3.3.0 | 2026-12-15 | Spotify inside the app · word-by-word lyrics · Hinglish + romanized Punjabi word timestamps · Jam chat · edge-to-edge fullscreen video · comments in the player menu |
| v3.2.5 | 2026-09-30 | Sign-in completes inside the app |

Older releases stay visible so their notes can be read, but **only the latest is current** — install the latest.

---

## 🔗 Links

| | |
|---|---|
| 📲 Download site | [web.anxhify.anxhora.shop](https://web.anxhify.anxhora.shop) |
| 🎧 Listen in the browser | [open.anxhify.anxhora.shop](https://open.anxhify.anxhora.shop) |
| 🔑 Share links / deep links | `https://anxhify.anxhora.shop/song/<id>` |
| 🆔 ANXHORA ID | [id.anxhora.shop](https://id.anxhora.shop) |
| 📺 TV sign-in | [id.anxhora.shop/mytv](https://id.anxhora.shop/mytv) |

Share links never point at YouTube Music: on a device with ANXHIFY installed the link opens the app on the song, otherwise the browser player takes over.

---

## 🐞 Reporting a problem

Open an **[issue](https://github.com/ANXHORA/anxhify-releases/issues)** with:

- the version (**Settings → About**)
- your Android version and device type (phone / TV)
- what you did, what you expected, what happened

For playback faults, attach **Settings → Advanced → Playback logs** — they record which stream client was tried and what the server answered.

---

## 📄 License

ANXHIFY is distributed under the **GNU General Public License v3.0**. The project keeps the copyright and licence notices of the open-source code it builds on; the full licence text ships with the source.

---

<div align="center">

**ANXHIFY is an independent project by ANXHORA.** Not affiliated with YouTube, Google or Apple.

<a href="https://github.com/ANXHORA/anxhify-releases/releases/latest"><b>⬇️ Download ANXHIFY</b></a> · <a href="https://open.anxhify.anxhora.shop"><b>🎧 Listen in the browser</b></a> · <a href="https://web.anxhify.anxhora.shop"><b>🌐 Download site</b></a>

</div>
