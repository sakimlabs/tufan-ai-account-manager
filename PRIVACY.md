# Privacy and Network Requests

This build is compiled entirely from this repository's public source.
There is no official server, no official cloud account, no telemetry
endpoint, and no sponsor/announcement/giveaway service.

## Outbound network requests

| Category | Destination | When | Notes |
| --- | --- | --- | --- |
| AI platform connections | Each provider's official domains (Muse, ChatGPT, Gemini, Claude) | Only when you add/open an account or send a message | Your login cookies and message content go directly to that provider; accounts connect directly (no proxy features) |
| Backup / sync | Your own WebDAV server, your self-hosted sync server, or LAN peers you explicitly pair with | Only when you configure and trigger it | Sync bundles are end-to-end encrypted; the passphrase stays on your devices |
| Update check | Disabled until the project repository is configured in `src-tauri/src/updater.rs` | Never in current builds | Builds never update from the upstream project |
| Browser companion | Localhost only (paired browser extension) | When you enable it in Settings | Pairing token required |

Local encrypted backup files (`.maam`) never leave your device unless you
move them yourself.

## Verifying builds

GitHub Actions builds publish `SHA256SUMS.txt` with each release. Verify
with `sha256sum -c SHA256SUMS.txt` (macOS: `shasum -a 256 -c SHA256SUMS.txt`),
or build from source yourself.
