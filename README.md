# homebrew-tap

Official Homebrew tap for [Corbase](https://corbase.app) ([GitHub](https://github.com/apogex/corbase)) - local-first Apple Health recovery, sleep, and endurance analytics for macOS.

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
