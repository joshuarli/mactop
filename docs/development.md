# Build and maintain mactop

Use Swift 6.4 and the macOS 27 SDK. The package deployment target is macOS 27.
Run commands from the repository root.

## Build and check

```sh
make build
make dev
make test
```

`make build` builds debug products and signs the debug mactop executable ad hoc. `make dev` also launches it.
`make test` runs XCTest. [ProcessReadersTests.swift](../Tests/mactopTests/ProcessReadersTests.swift) covers process ranking, CPU deltas, ps parsing, and network counters.
Other tests cover network source accounting, coordinator pause/resume history, CPU core kinds, live process IDs, and command help. They do not exercise AppKit views or live NetworkStatistics callbacks.

`make lint` checks architectural rules with Bylaws (expected on PATH): layer direction, UI-free Core and Platform, final classes, checked concurrency, no task sleep, no print. The Makefile has no format target.

## Install from source

```sh
make install
```

The [Makefile](../Makefile) builds release products, creates and signs an app bundle, installs `/Applications/mactop.app`, and installs `~/.local/bin/mactop`.
It also registers `~/Library/LaunchAgents/com.mactop.plist` and starts mactop.
Set `PREFIX` to change the binary's installation prefix. The app and LaunchAgent locations remain fixed.
Installation replaces an existing app at that path.

```sh
make uninstall
make clean
```

`make uninstall` removes the binary, app, and LaunchAgent. Use the same `PREFIX` used for installation.
`make clean` cleans Swift package artifacts and generated app/icon files.

## Release

The [release workflow](../.github/workflows/release.yml) runs manually through `workflow_dispatch`.
Preflight requires dispatch on the default branch; every other workflow run for the commit must complete as success, skipped, or neutral.
It builds the release mactop product on the `xcode-27` runner and publishes a tar.xz archive as a GitHub pre-release tagged `release-<commit>`.
The workflow packages a bare executable, not the app bundle or LaunchAgent created by `make install`.
It runs `swift test` before publishing the artifact. It does not lint, sign the binary, or notarize it.
