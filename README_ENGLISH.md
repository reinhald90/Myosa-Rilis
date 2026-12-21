<div align="center">

# Myosa App

**An AI assistant that works directly on your server — from your phone.**

Official APK distribution for Myosa App (Android). Powered by a FastAPI backend with an agent loop, file control, terminal, and device channel.

[![Rilis terbaru](https://img.shields.io/github/v/release/reinhald90/Myosa-Rilis?label=version&style=flat-square)](https://github.com/reinhald90/Myosa-Rilis/releases/latest)
[![Unduhan](https://img.shields.io/github/downloads/reinhald90/Myosa-Rilis/total?label=downloads&style=flat-square)](https://github.com/reinhald90/Myosa-Rilis/releases)
[![Platform](https://img.shields.io/badge/Android%205.0%2B-3DDC84?style=flat-square&logo=android&logoColor=white)](#requirements)
[![Lisensi](https://img.shields.io/badge/MIT-7C6CF0?style=flat-square)](#license)

[**⬇ Download latest APK**](https://github.com/reinhald90/Myosa-Rilis/releases/latest) · [All releases](https://github.com/reinhald90/Myosa-Rilis/releases) · [Issues](https://github.com/reinhald90/Myosa-Rilis/issues)

**Bahasa / Languages:** [Indonesia](README.md) · [English](README_ENGLISH.md) · [Español](README_ES.md) · [日本語](README_JA.md) · [中文](README_ZH.md)

</div>

---

## Screenshots

<div align="center">

  <img src="https://raw.githubusercontent.com/reinhald90/Myosa-Rilis/main/screenshots/v190-chat.png" width="190" alt="Chat">
  <img src="https://raw.githubusercontent.com/reinhald90/Myosa-Rilis/main/screenshots/v190-agent.png" width="190" alt="Agent">
  <img src="https://raw.githubusercontent.com/reinhald90/Myosa-Rilis/main/screenshots/v190-lainnya.png" width="190" alt="Lainnya">

  <img src="screenshots/05-vps.png" width="190" alt="VPS">
  <img src="screenshots/06-settings.png" width="190" alt="Settings">
  <img src="screenshots/07-about.png" width="190" alt="About">
  <img src="screenshots/08-phone.png" width="190" alt="Phone">

<sub>Captured from build 1.9.0 (navigation rail) against a real server.</sub>

</div>

---

## About

Myosa App is the Android client for **Myosa Agent** — an AI assistant that does not just answer, it actually executes: reading and writing files, running server commands, monitoring services, and controlling an Android device.

Every system-changing action is surfaced as an explicit permission request. Nothing happens silently.

## Features

| Capability | Description |
|---|---|
| **Streaming chat** | Token-by-token answers over WebSocket, code blocks with copy button |
| **Server control** | Read/write files, terminal, service monitoring, logs, system status |
| **Device control** | Battery, storage, network, sensors, camera, location, SMS, TTS |
| **Chat history** | Persisted on the server, searchable and reopenable |
| **Multimodal** | Attach images; sent inline to the model |
| **Work modes** | dev, eng, ops, cyber, data, research — each with behaviour guidance |
| **Permission levels** | L0 read-only up to L3 full control, changeable anytime |
| **Navigation rail** | Chat, Agent, Files, Terminal, Phone always one tap away |

## Download & Install

1. Open the [Releases](https://github.com/reinhald90/Myosa-Rilis/releases/latest) page.
2. Download the latest `myosa-agent-<version>.apk`.
3. Open the file on your device and allow **"install from this source"** if prompted.
4. Launch the app and fill in the **backend URL** and **token** on the Server tab.

> APKs are signed with the same release key, so updates install over previous versions without wiping data.

## Version history

| Version | Build | Highlights | File |
|---|---|---|---|
| **1.8.1** | 13 | Claude-style command card (`⏺ Tool(args)` + `⎿`) | `myosa-agent-1.8.1.apk` |
| **1.6.0** | 10 | Terminal-style command card, phone control Dynamic Island, 5 new features | `myosa-agent-1.6.0.apk` |
| **1.5.1** | 9 | Icon navigation rail, inline markdown code fix | `myosa-agent-1.5.1.apk` |
| 1.4.0 | 8 | UI/UX polish: design tokens, new components, new header & composer | `myosa-agent-1.4.0.apk` |
| 1.0.0 | 1 | Inline image attachments to the model | `myosa-agent-multimodal.apk` |
| 1.0.0 | 1 | Initial build: streaming chat, server & device control | `myosa-agent-v1.3.apk` |

Every release includes changelog notes, file size, and `sha256` fingerprint.

## Verify your download

```bash
sha256sum myosa-agent-1.8.1.apk
# 876d4557572b07386cf2fa2c7b0cce29765b0c8f6118dc32a28c313340abcf44
```

```powershell
Get-FileHash myosa-agent-1.8.1.apk -Algorithm SHA256
```

## Requirements <a id="requirements"></a>

- **Android 5.0 (API 21)** or newer
- A server running **Myosa Backend** (FastAPI) reachable from the device
  (HTTPS, SSH tunnel, or WireGuard)
- An AI provider API key (OpenAI-compatible), entered in the app

## Architecture

```
Android App (Flutter)
   ├── WS  /ws/chat    → chat + agent loop (streaming)
   ├── WS  /ws/phone   → device channel (native + Termux:API)
   └── REST /api/*     → files, settings, history, doctor, team
            ↓
FastAPI Backend 2.0.0 (uvloop + httptools + orjson + gzip)
            ↓
Myosa Agent engine → AI provider (OpenAI-compatible)
```

## Security

- Every system-changing action requests explicit approval in the app.
- Hard rules that permissions cannot override: delete root/home, format disks,
  shut down the server, disable SSH/firewall, delete accounts, delete logs.
- An auth token is required for all endpoints and WebSocket channels.
- API keys and tokens live on the server, never inside the APK.

## Support

- **Bugs or suggestions:** [Issues](https://github.com/reinhald90/Myosa-Rilis/issues)
- **Release notes:** [Releases](https://github.com/reinhald90/Myosa-Rilis/releases)

## License <a id="license"></a>

Released under the **MIT License**. Use, modify, and redistribute with attribution.

---

<div align="center">

**Built and maintained by [Azure Tech](https://github.com/reinhald90) · [@reinhald90](https://github.com/reinhald90)**

<sub>Myosa App — an assistant that actually works, not just answers.</sub>

</div>