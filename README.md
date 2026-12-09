# DeepMotionCode

**Hybrid Programmatic Motion Graphics & Video Studio** — compose React 19, Tailwind CSS, GSAP, Framer Motion, Canvas 2D scenes, frame-synced voiceovers, and procedural sound effects into deterministic 30 fps H.264 MP4 videos.

> **Proprietary & Closed-Source Software.** This public repository hosts official desktop releases, checksums, release notes, and product announcements.

---

## Download Windows Desktop (`v2.0.15`)

- **Windows Installer (`x64`):** [Download Latest Installer (`DeepMotionCode-2.0.15-x64.exe`)](https://github.com/XTN-xtechnext/DeepMotionCode/releases/latest)
- **Checksums & Manifest:** `SHA256SUMS.txt` and `release.json` are attached to every GitHub Release.
- **Universal Plugin Archive:** `dmc-engine.plugin` for standalone external agents and sandboxes.

### Automatic In-App Updates
- DeepMotionCode bundles its Agent SDK, Electron shell, and core runtimes together in each signed/verified release.
- Check and install new releases directly inside the app (**Footer → Updates** or **Settings → Setup**) with automatic **SHA-256 checksum verification** against official GitHub Releases.
- Third-party **GitHub Skills** can still be updated independently from **Customize → Skills** or the Footer Updates popover.

---

## DeepMotionCode Web Studio — *Coming Soon*

A browser-native **DeepMotionCode Web Studio** is currently in development and coming soon:
- **Local Chrome Execution:** Scene authoring, live preview, and rendering run locally in Google Chrome on your machine.
- **Supabase Cloud Backend & Google Sign-In:** Account sync, workspace cloud backup, and secure Google OAuth authentication powered by Supabase.

*(Stay tuned to this repository's Releases page for early preview announcements.)*

---

## Highlights (`v2.0.15`)

- **Hybrid Scene Engine:** React 19 + JSX/TSX, Tailwind CSS, GSAP, Framer Motion, and declarative Canvas 2D scenes inside one timeline.
- **Voice & Procedural Sound Design:** Frame-synced ElevenLabs / local SAPI narration, word-level Whisper CPU timing alignment, procedural SFX synthesis, and automatic -14 LUFS loudness mastering.
- **Sealed & Hardened Desktop Packaging:** Sealed `app.asar` with embedded ASAR integrity verification, Electron security fuses, isolated OS keychain / Windows DPAPI vault, and global + per-route rate limiting.
- **Independent GitHub Skills, Plugins & MCPs:** Progressive-disclosure design playbooks from GitHub alongside extensible MCP integrations.

---

## System Requirements (Windows)

- **OS:** Windows 10 / Windows 11 (`x64`)
- **Browser Engine:** Microsoft Edge or Google Chrome (installed on the machine for headless frame capture)
- **Optional:** Git for Windows (for Bash tool execution) and Python 3 (for optional local neural/TTS utilities)

---

## License

Copyright (c) 2026 DeepMotionCode. All rights reserved. Proprietary and confidential (`UNLICENSED`). See [LICENSE](LICENSE).
