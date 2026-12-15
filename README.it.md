<h1 align="center">🧠 Synapse</h1>

<p align="center"><b>A private AI assistant that runs entirely on your own PC. Offline by default: your data never leaves your machine.</b></p>

<p align="center">
<img alt="Platform" src="https://img.shields.io/badge/platform-Windows_10_%7C_11-0078D6?style=for-the-badge&logo=windows&logoColor=white&labelColor=555"> <img alt="Status" src="https://img.shields.io/badge/status-active_development-F07F2F?style=for-the-badge&labelColor=555"> <img alt="Privacy" src="https://img.shields.io/badge/privacy-local_first-2EA44F?style=for-the-badge&labelColor=555"><br>
<img alt="GPU" src="https://img.shields.io/badge/GPU-RTX_3050_8GB-76B900?style=for-the-badge&logo=nvidia&logoColor=white&labelColor=555"> <img alt="LLM" src="https://img.shields.io/badge/LLM-Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white&labelColor=555"> <img alt="License" src="https://img.shields.io/badge/license-proprietary-8A2BE2?style=for-the-badge&labelColor=555">
</p>

<p align="center">English · <a href="README.it.md">Italiano</a></p>

![Synapse demo](docs/images/synapse-demo.gif)

*Login screen, then a question answered offline by the local model.*

## 💡 What it is

Synapse runs a large language model locally on your PC. No cloud, no subscription, no data sent anywhere. The internet stays off unless you explicitly turn it on.

- **Private by design.** A local LLM answers on your own hardware.
- **Runs on consumer hardware.** Built and tested on a single RTX 3050 with 8 GB of VRAM.
- **Two interfaces, one assistant.** A minimal desktop HUD for quick questions, and a web app for longer work.

## 🖥️ Interfaces

### Desktop HUD

A small, Dynamic Island-style bar that stays out of your way. Opens and closes with `Alt + Space`, is click-through when idle, and has a status dot (ready, generating, unavailable). It remembers the conversation and keeps a saved chat history.

| Compact | Expanded |
|---|---|
| ![HUD compact](docs/images/hud-compact.png) | ![HUD expanded](docs/images/hud-expanded.png) |
| Just the toolbar | Toolbar with the input field |

### Web app

The full workspace, as a desktop window or in the browser: projects, searchable conversation history, and optional remote access through Cloudflare Tunnel, behind a login.

![Login screen](docs/images/login.png)

## 🚀 Features

| Feature | What it does |
|---|---|
| Local document search | Ask questions about PDF, Word, OpenDocument and Excel files. Answers cite their sources |
| Long-term memory | Remembers useful facts across sessions, encrypted on your PC. Review or delete anytime |
| Offline voice | Speech-to-text (faster-whisper) and text-to-speech (Piper), no internet needed |
| Built-in utilities | Calculator, unit conversion, date and time, reminders |
| Offline Italian geography | 63,000+ places from GeoNames, with details and distances |
| Mixed mode (optional) | Anonymous web search, only when you enable it |

## 🔒 Security and privacy

- Offline by default: going online is always your choice
- Local-only backend: remote access only through an authenticated tunnel
- Salted password hashing, with a mandatory password change on first login
- Role-based access: admin functions are restricted to admins
- Encryption at rest for local data (Windows DPAPI)
- Optional firewall rule to block all outbound traffic
- Prompt-injection aware: documents and web results are treated as data, never as instructions

## ⚙️ Requirements

- Windows 10 or 11
- NVIDIA GPU with 8 GB+ VRAM (tested on an RTX 3050 8 GB)
- [Ollama](https://ollama.com/) with at least one model (default: `qwen2.5:7b`)

## 🆕 Recent changes (October 2026)

- New minimal desktop HUD
- Agent mode removed: the assistant no longer runs commands or edits files, which shrinks the attack surface
- Security hardening across authentication, access control and network exposure
- Conversation memory and chat history in the HUD

## 🗺️ Roadmap

Done: local LLM via Ollama, document search with citations, encrypted memory, offline voice, utilities and geography, optional web search, remote access, new HUD, security hardening.

Next:
- [ ] Redesigned web interface
- [ ] Light and dark themes
- [ ] Multi-monitor support and more HUD settings
- [ ] Faster responses

## 🕰️ History

- **January to April 2026:** first version. It didn't hold up, so instead of patching it I deleted it and started over.
- **June 2026:** complete rewrite. This is the current Synapse, developed continuously since then: 150+ hours so far, including a full-time month in July.

## 👤 Author

Stefano, 17-year-old maker from Italy. [Website](https://stefanoud-lgtm.github.io/)

## 📄 License

© 2026 Stefano. All rights reserved.

Synapse is proprietary software. The source code is not public. No part of this repository (text, images, documentation) may be copied, modified, redistributed or used commercially without written permission from the author.

Information and collaborations: licensing@thexxaixx.uk
