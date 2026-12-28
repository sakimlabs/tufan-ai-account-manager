<p align="center">
  <img src="docs/images/app-icon.png" alt="Tufan AI Account Manager" width="150" />
</p>

<h1 align="center">Tufan AI Account Manager</h1>

<p align="center">
  <strong>All your AI accounts. One app. Fully isolated sessions.</strong><br/>
  Manage unlimited Muse, ChatGPT, Gemini, Claude and DeepSeek accounts side by side —
  each signed in inside the app, each with its own separate session.
</p>

<p align="center">
  <img src="public/logos/muse.png" alt="Muse" width="42" />&nbsp;&nbsp;
  <img src="public/logos/chatgpt.svg" alt="ChatGPT" width="42" />&nbsp;&nbsp;
  <img src="public/logos/gemini.svg" alt="Gemini" width="42" />&nbsp;&nbsp;
  <img src="public/logos/claude.svg" alt="Claude" width="42" />&nbsp;&nbsp;
  <img src="public/logos/deepseek.svg" alt="DeepSeek" width="42" />
</p>

<p align="center">
  <a href="https://github.com/sakimlabs/tufan-ai-account-manager/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/sakimlabs/tufan-ai-account-manager?label=version&color=2563eb" /></a>
  <img alt="Platforms" src="https://img.shields.io/badge/platforms-Windows%20%7C%20Linux%20%7C%20macOS%20%7C%20Android-0f172a" />
  <img alt="License" src="https://img.shields.io/badge/license-Apache--2.0-64748b" />
</p>

<p align="center">
  <a href="https://github.com/sakimlabs/tufan-ai-account-manager/releases/latest"><strong>⬇ Download the latest version</strong></a>
  &nbsp;·&nbsp;
  <a href="https://sakim.xyz/">sakim.xyz</a>
</p>

> **Current version: v1.2.3** — the final release. Windows, Linux, macOS and Android
> builds are published on the
> [Releases page](https://github.com/sakimlabs/tufan-ai-account-manager/releases/latest).

---

## ✨ Features

### Accounts
- **Unlimited accounts** for every provider — Muse, ChatGPT, Gemini, Claude and
  DeepSeek. No 5- or 10-account limit.
- **Isolated sessions** — every account has its own separate login session and
  profile, so accounts never mix.
- **Sign in inside the app** — ChatGPT and Gemini sign-up/sign-in happen in the
  app itself, not in an external browser.
- **Edit accounts** — display name, account group and custom time zone can be
  changed at any time.
- **Drag and drop** accounts in the left list to set their serial order for every
  provider; the dashboards always show the same order.
- **Pause / Resume** per account — a paused account stays paused (even after
  backup & restore) until you press Resume, and frees its resources meanwhile.

### Dashboards
- **Home dashboard** — Total, Active, Paused and Need sign in at a glance, with
  the app version shown under *Active now*.
- **Provider dashboards** — click Muse, ChatGPT, Gemini, Claude or DeepSeek to
  open that provider's own dashboard with detailed, scrollable account cards
  (Pause/Resume, Edit and Delete on every card).
- **Quota at a glance** — the quota bar is proportional: the used portion is
  orange/red, the remaining portion stays green. Real quota data is shown where
  the provider offers it (Muse and ChatGPT); other providers show “—” instead
  of invented numbers.
- **Premium glass design**, fully **responsive** at every window size and on
  every device. Dark theme is the default; a clean white Light theme is included.

### Reply notifications 🔔
- A **system notification + sound** when any AI provider replies — Muse,
  ChatGPT, Gemini, Claude and DeepSeek.
- Works for typed messages, **voice replies**, replies from another device and
  background replies — the watcher is always on.
- Customize in **Settings → Notifications**: on/off, sound on/off, volume and
  built-in alert sounds, plus a **Test notification** button.
- Want notifications even while the chat is open? Untick
  *“Notify only in the background or outside the active chat”* and press **Save**.

### Backup & Restore 🔐
- **One encrypted backup file** (`.maam`, AES-256-GCM) containing all accounts,
  login sessions and settings.
- Delete and reinstall the app — or move to another device — restore the file
  with the same passphrase, and every account comes back **already signed in**.
- Separate, simple **Create backup** (choose where to save) and
  **Restore backup** (choose the file) options, with step-by-step guidance
  inside the section.

### And more
- **Check for Updates** in Settings — new GitHub releases are downloaded and
  checksum-verified before you choose **Install & Update**.
- **Accent colors** that show their real colors, bright readable text, and an
  English-only interface everywhere.
- The same interface and functionality on **Windows, Linux and macOS**, plus an
  **Android** app.
- No account for the app itself — there is no app sign-in/sign-up. Your AI
  accounts and sessions stay on your device.

---

## ⬇ Download & Install

Get the installer for your platform from the
**[latest release](https://github.com/sakimlabs/tufan-ai-account-manager/releases/latest)**:

| Platform | File | Install |
|---|---|---|
| **Windows** | `…-windows-x64-setup.exe` | Run the setup. If SmartScreen appears, choose **More info → Run anyway**. |
| **Linux** | `…-linux-x64.deb` or `…-linux-x64.AppImage` | Install the `.deb` with your package manager, or make the AppImage executable and run it. |
| **macOS** | `…-macos-universal.dmg` | Open the DMG and drag the app to **Applications**. First launch: right-click the app → **Open → Open** (or **System Settings → Privacy & Security → Open Anyway**). |
| **Android** | `…-android-release.apk` | Install the signed APK; updates install over the previous version. |

A browser-extension zip and `SHA256SUMS.txt` checksums are included in every release.

## 🚀 Quick start

1. Install the app and open it — the **Home dashboard** appears first.
2. Click a provider (Muse, ChatGPT, Gemini, Claude or DeepSeek), then
   **Add account** and sign in inside the app.
3. Add as many accounts as you like; drag them in the left list to set the order.
4. Pause accounts you are not using; press **Resume** when you need them again.
5. Create an encrypted backup in **Settings → Backup & Restore** and keep the
   file and passphrase somewhere safe.

## 🔐 Backup & Restore guide

**Create a backup:** Settings → Backup & Restore → **Create backup** → set a
passphrase → choose where to save the single `.maam` file. It contains all
accounts, login sessions and settings. The passphrase cannot be recovered —
store it safely.

**Restore:** Settings → Backup & Restore → **Restore backup** → choose the
`.maam` file → enter the **same passphrase**. All accounts return signed in,
including their paused/active state.

> If a provider itself expires or revokes a session on its servers, sign in to
> that account once and take a fresh backup.

## 🛠 Building from source

Builds run in GitHub Actions (`.github/workflows/release.yml`): Windows (NSIS),
Linux (deb + AppImage), macOS (universal DMG) and Android (signed APK). Run the
**Build installers** workflow manually from the Actions tab, or push a `v*` tag
to publish a release.

Local development:

```bash
npm ci
npm run tauri dev
```

## 📄 License

Licensed under the [Apache License 2.0](LICENSE). See [NOTICE](NOTICE).

---

<p align="center">
  <img src="docs/images/app-icon.png" alt="" width="48" /><br/>
  <strong>Developed by Md. Sakim</strong><br/>
  <a href="https://sakim.xyz/">sakim.xyz</a>
</p>
