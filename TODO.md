Prefix: MAC
Next: 18

### MAC-17 · P3 · No version output to name the installed build

- **Area:** Owned-tool CLI
- **Where:** `Sources/mactop/UI/CommandHelp.swift`; `Tests/mactopTests/CommandHelpTests.swift`; https://github.com/joshuarli/usr/blob/728d4a2b/dotfiles/base/.agents/standards/design-cli.md#owned-tools
- **Problem:** `mactop` has no `--version`, so nothing on the command line says which build is installed. Read in source; it runs only on macOS.
- **Recommendation:** Print the name, the version and the source revision embedded at build time for `--version`, and end it with the maintainer footer once when stdout is a terminal. Keep the redirected output one plain line. Test both on a PTY and redirected.
- **Acceptance:** A PTY test and a redirected test cover the version output, and the next release prints it.
- **Fix with:** none
- **Effort:** S

### MAC-16 · P4 · The syncHistory parameter is plumbed but ignored by every popup update

- **Area:** Navigability
- **Where:** `Sources/mactop/UI/MactopApp.swift:352`, `Sources/mactop/UI/MactopApp.swift:362`, `Sources/mactop/UI/MetricPopups.swift:666`, `Sources/mactop/UI/MetricPopups.swift:858`, `Sources/mactop/UI/MetricPopups.swift:1095`, `Sources/mactop/UI/MetricPopups.swift:1418`
- **Problem:** `refreshPopup(at:syncHistory:)` forwards a flag that all four popup `update` methods discard as `syncHistory _:`; the only caller passes `true`. Since MAC-13 made the coordinator refresh on history enable, opening a panel no longer depends on this flag, so it reads as a live control while doing nothing.
- **Recommendation:** Remove the parameter from `refreshPopup` and the four popup updates.
- **Fix with:** none
- **Effort:** S

