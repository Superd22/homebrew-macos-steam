# homebrew-macos-steam

Homebrew tap for [**macos-steam**](https://github.com/Superd22/macos-steam) — play
Windows-only Steam titles from the native macOS Steam client, on Apple Silicon, through
CrossOver.

```sh
brew tap Superd22/macos-steam
brew install macos-steam-shim
```

Then quit Steam and open **Steam (macOS Play)** instead of Steam.app.

## Why this builds from source

There is no Apple Developer ID for this project yet. An unsigned, un-notarized app that
arrives as a *download* is blocked behind System Settings → "Open Anyway" on macOS 14+ —
disqualifying for something that injects into Steam. A binary built **on your machine**
never receives the quarantine bit, so Gatekeeper never interrogates it.

So the formula pulls a source tarball and builds it locally. Homebrew supplies the
cross-compiler (`mingw-w64`); everything else comes from the Xcode command line tools that
Homebrew already requires.

## Requirements

- Apple Silicon Mac, macOS 14+
- [CrossOver](https://www.codeweavers.com/crossover) at `~/Applications/CrossOver.app`
- The native macOS Steam client, installed and signed in **online**

## What it installs

| Path | What |
| --- | --- |
| `~/Library/Application Support/macos-steam-shim/` | the payload, versioned, with a `receipt.json` of every file and hash |
| `~/Applications/Steam (macOS Play).app` | the launcher you click instead of Steam.app |

Valve's Steam.app is never modified.

```sh
macos-steam-shim --verify      # re-hash what is installed against the receipt
macos-steam-shim --receipt     # version, files, what it was exercised against
macos-steam-shim --overlay 0   # turn the Steam overlay off
macos-steam-shim --rollback    # swap back to the previous version
macos-steam-shim --uninstall   # launcher + payload + logs
```

## This repo is generated

`Formula/macos-steam-shim.rb` is rendered and pushed by the release workflow in the
[source repo](https://github.com/Superd22/macos-steam) on every tag. Do not edit it here —
edit `src/installer/packaging/macos-steam-shim.rb.in` there.

Issues and pull requests belong on the source repo.
