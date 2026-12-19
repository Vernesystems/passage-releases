<div align="center">

# Passage — Public Releases

**Capture first, structure later — a local-first agentic note-taking app for fast, topic-jumping thinkers.**

[![Latest Release](https://img.shields.io/badge/Android-v0.1.0--alpha.1-1d56a8)](https://github.com/Vernesystems/passage-releases/releases/tag/v0.1.0-alpha.1)
[![Signed APK](https://img.shields.io/badge/APK-signed%20%C2%B7%20SHA--256%20verified-106938)](#verify-apk-signature--checksum)
[![Local-First](https://img.shields.io/badge/privacy-local--first%20%C2%B7%20zero%20telemetry-5a636e)](#download-v010-alpha1)

[Product Page](https://vernesystems.com/products/passage) · [All Releases](https://github.com/Vernesystems/passage-releases/releases)

<br />

<table>
  <tr>
    <td align="center" width="33%">
      <img alt="Passage zero-choice append-only note stream with smart pills" src="docs/screenshots/stream.png" width="240" />
      <br />
      <sub><b>Capture Stream</b> — zero-choice notes &amp; smart pills</sub>
    </td>
    <td align="center" width="33%">
      <img alt="Passage inline interactive draggable flow diagram card" src="docs/screenshots/diagram.png" width="240" />
      <br />
      <sub><b>Inline Diagrams</b> — sketch cleanup &amp; draggable nodes</sub>
    </td>
    <td align="center" width="33%">
      <img alt="Passage gold Rule card parsed into automated triggers and actions" src="docs/screenshots/rules.png" width="240" />
      <br />
      <sub><b>Rule Cards</b> — natural-language triggers &amp; resurfacing</sub>
    </td>
  </tr>
</table>

</div>

---

Public Android downloads for **Passage**. This repository holds signed release binaries, checksums, and release notes only; the application source is private.

## Download (`v0.1.0-alpha.1`)

Pick the ABI that matches your device (`arm64-v8a` covers almost all modern Android phones; `x86_64` is for emulators and x86 tablets).

| Architecture | File | Size |
| --- | --- | --- |
| **Android `arm64-v8a`** *(most phones)* | [`passage-v0.1.0-alpha.1-android-arm64-v8a.apk`](https://github.com/Vernesystems/passage-releases/releases/download/v0.1.0-alpha.1/passage-v0.1.0-alpha.1-android-arm64-v8a.apk) | 82.70 MB |
| **Android `x86_64`** *(emulators / x86)* | [`passage-v0.1.0-alpha.1-android-x86_64.apk`](https://github.com/Vernesystems/passage-releases/releases/download/v0.1.0-alpha.1/passage-v0.1.0-alpha.1-android-x86_64.apk) | 89.33 MB |
| **Checksums** | [`SHA256SUMS.txt`](https://github.com/Vernesystems/passage-releases/releases/download/v0.1.0-alpha.1/SHA256SUMS.txt) | — |

---

## Verify APK Signature & Checksum

Every APK published here is signed with the official Passage release key, whose signing certificate SHA-256 fingerprint is:

```text
6C:E9:F0:D8:29:54:51:D9:BE:0E:AB:F9:6F:43:9B:E7:98:50:DD:8B:0B:CC:EE:E0:40:9E:87:CC:8F:1B:08:5D
```

Verify both the signing certificate and file hash before installing:

```sh
# 1. Verify the APK signing certificate matches the fingerprint above
apksigner verify --print-certs passage-v0.1.0-alpha.1-android-arm64-v8a.apk

# 2. Verify the file SHA-256 digest against SHA256SUMS.txt
sha256sum -c SHA256SUMS.txt --ignore-missing
```

---

Designed and built by [Verne Ltd.](https://vernesystems.com)
