<p align="center">
  <img src="docs/images/app-icon.png" alt="Tufan AI Account Manager icon" width="160" />
</p>

# Tufan AI Account Manager

Manage multiple AI accounts — **Muse, ChatGPT, Gemini, Claude and DeepSeek** — in
isolated sessions, with group chats, MCP support, and encrypted account
backup. Developed by Md. Sakim. Website: https://sakim.xyz/

Platforms: **Windows, Linux, Android, macOS** (iOS is not supported).

Current version: **1.1.3**.

## Features

- Add and switch between multiple accounts per platform (Muse, ChatGPT,
  Gemini, Claude, DeepSeek), each with its own isolated login session.
- Group chats across accounts, notes, prompt templates and translation.
- **Backup & Restore**: one encrypted `.maam` file (AES-256-GCM) with all
  accounts, login sessions, settings, group chats and notes — delete and
  reinstall the app, restore the file, and accounts come back signed in
  (Settings → Backup & Restore). Also WebDAV sync/auto-sync, LAN/file sync,
  and optional
  self-hosted sync server (`sync-server/`, `sync-server-cf/`).
- English-only user interface.
- No official cloud account: there is no sign-in/sign-up for this app
  itself, no telemetry endpoint, and update checks stay disabled until the
  project repository is configured (see `src-tauri/src/updater.rs`).

## Building

Builds run in GitHub Actions (`.github/workflows/release.yml`): Windows
(NSIS), Linux (deb + AppImage), macOS (universal DMG) and Android (APK).
Run it manually from the Actions tab, or push a `v*` tag to publish a
release. Android release builds need the keystore secrets documented at
the top of the workflow; use `android_variant=debug` for a test APK
without a keystore.

Local development:

```bash
npm ci
npm run tauri dev
```
