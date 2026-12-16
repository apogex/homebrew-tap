# homebrew-tap

Official Homebrew tap for [Corbase](https://github.com/apogex/corbase) — a local-first Apple Health and endurance training analytics desktop app.

## Installation

```bash
brew install --cask apogex/tap/corbase
xattr -cr "/Applications/Corbase.app"
```

> Corbase is currently distributed without a paid Apple Developer certificate, and Homebrew 5+ removed `--no-quarantine`. Run `xattr -cr "/Applications/Corbase.app"` once after the first install (or open **System Settings → Privacy & Security → Open Anyway**) so macOS Gatekeeper allows the unsigned app to launch.

## Upgrade

```bash
brew upgrade --cask corbase
```

## Uninstall

```bash
brew uninstall --cask corbase
```

To also remove local Corbase data, caches, and preferences:

```bash
brew uninstall --cask --zap corbase
```
