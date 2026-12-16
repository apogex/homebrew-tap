# homebrew-tap

Official Homebrew tap for [Corbase](https://github.com/apogex/corbase) — a local-first Apple Health and endurance training analytics desktop app.

## Installation

```bash
brew install --cask --no-quarantine apogex/tap/corbase
```

> `--no-quarantine` skips attaching macOS `com.apple.quarantine` so the unsigned open-source app launches without Gatekeeper warnings.

## Upgrade

```bash
brew upgrade --cask --no-quarantine corbase
```

## Uninstall

```bash
brew uninstall --cask corbase
```

To also remove local Corbase data, caches, and preferences:

```bash
brew uninstall --cask --zap corbase
```
