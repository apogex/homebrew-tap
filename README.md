# homebrew-tap

Official Homebrew tap for [Corbase](https://corbase.app) ([GitHub](https://github.com/apogex/corbase)) - local-first Apple Health recovery, sleep, and endurance analytics for macOS.

## Installation

```bash
brew install --cask apogex/tap/corbase
```

> Official macOS builds are **code-signed with Developer ID and notarized by Apple** - no Gatekeeper or Terminal workarounds required. Upgrading from an unsigned `v1.1.x` build? macOS may prompt once to re-allow folder access (`Downloads` / `iCloud Drive`) because of the new Developer ID signature.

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
