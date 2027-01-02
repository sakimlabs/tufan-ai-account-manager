## v1.3.2

- Check for Updates now only checks: nothing downloads automatically. When a new version is available, click "Download update" to download and verify it, then "Install & Update" to install.

## v1.3.1

- Account notes/tags: add a short note to any account from Edit account; it shows in the account list and on dashboards, and account search matches notes too.
- Duplicate email warning: accounts on the same provider that share the same email now show a "Duplicate email" badge in the account list and on dashboards.
- Export account list to CSV from the Home dashboard (provider, name, email, group, status, paused, quota left %, used %).
- Quota-low notification: Muse and ChatGPT accounts warn once when remaining quota drops to 10% or below, and re-arm after the quota recovers.
- Recent accounts: the Home dashboard now lists the 5 most recently opened accounts for one-click reopening (paused accounts open their info panel).
- Keyboard account switching (Ctrl/Cmd+1-9 and Ctrl+Arrow / [ ]) now follows the visible account order (pinned first, then your manual order) and never resumes a paused account.

- Quota reset countdown: provider dashboard and paused account panel now show "Resets in Xd Yh" when the reset date is known.
- Backup verify: in Backup & Restore, verify a .maam file and passphrase and see how many accounts and login sessions it contains, without restoring anything.
- Diagnostics export: Settings now exports a diagnostics file (version, platform, recent log with secrets redacted) for bug reports.
- Session expiry warning: accounts whose login session expires within 7 days are flagged on the Home dashboard and provider dashboard.
- Fixed overlapping account-list layout on Linux: the collapse button no longer covers the search box, and account rows (Paused/same-IP badges, Pause/Edit buttons, quota text) no longer crowd or clip in a narrow list.
- Low-memory mode: Settings now offers warm-account limits of 1, 2 or 3 for weaker PCs, with the current choice highlighted.
- Account search is clearer ("Search accounts…") and bulk Pause all / Resume all buttons were added to each provider dashboard.
- Auto-backup reminder: the Home dashboard reminds you when no backup has been created for 7 days, with Create backup and Remind me later actions.
- Reduced lag/hang on Linux (Ubuntu): at most 3 account pages are kept warm (the open account plus 2 in the background) instead of 10, idle background pages are released after 15 minutes instead of 30, and unchanged window layout no longer forces repeated relayouts. Switching to an account that is no longer warm reloads its page.
- Fixed blank account page on Linux: clicking an account showed an empty stage that never loaded, even after refresh. The account page is now placed directly over the stage area, above the manager UI, while the sidebar and account list stay clickable.
- Fixed Linux app not responding to clicks (only minimize/maximize/close worked) after installing v1.2.6: the account webview layer covered the whole window and intercepted every click. The manager UI and account pages now sit side by side in one surface, so the sidebar, account list and settings are clickable again.
- Fixed blank account page on Windows (account webview could stay hidden behind the stage) and Linux account page covering the whole window/sidebar (native webview now positioned over the stage area only).
- Fixed a Chinese placeholder name ("Account waiting to sign in") that could appear for newly added accounts; the whole interface is English-only and existing placeholder names are migrated automatically.
- Quota bars are now proportional everywhere (provider dashboard, paused account panel and account list): the used portion shows orange/red and the remaining portion green, matching the Used % / % left text.
- Version display fixed: the app version now shows correctly on the Home dashboard under "active now" and in Settings → About (previously stuck on "Version …").
- Reply notifications now work for every provider (Muse, ChatGPT, Gemini, Claude and DeepSeek): the watcher is always on, so replies arriving by voice, from another device or in the background also trigger a system notification and sound, not only typed messages.
- Premium glassy Home and provider dashboards with premium Total, Active, Paused and Need sign in stat cards.
- Drag and drop accounts in the left list to set their serial order for every provider; dashboards show the same order.
- Quota bar fixed: the orange/red portion matches Used % and the remaining portion stays green; Used % in orange and % left in green.
- Clean white premium Light theme for dashboards, About and Settings with clear contrast; Dark remains the default for new installs.
- Brighter, clearer text and fixed Accent Color swatches showing their real colors.
