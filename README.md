# GaiaDesk releases

[![Latest release](https://img.shields.io/github/v/release/Gaia-Desk/gaiadesk-releases?label=latest)](https://github.com/Gaia-Desk/gaiadesk-releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Gaia-Desk/gaiadesk-releases/total)](https://github.com/Gaia-Desk/gaiadesk-releases/releases)

Official downloads of **[GaiaDesk](https://gaiadesk.net)**, fast and secure
remote desktop software for remote access, remote support and unattended
access on macOS, Windows and Linux (an alternative to TeamViewer, AnyDesk and
RustDesk). Every release here carries the GaiaDesk app installers, the
QuickSupport app, the GaiaDesk Viewer, the `gaiadesk-cli` command line
binaries, and the files the in-app auto-updater reads.

**[Download the latest release](https://github.com/Gaia-Desk/gaiadesk-releases/releases/latest)**
· or pick your platform at [gaiadesk.net/download](https://gaiadesk.net/download)

This repository holds release files only. GaiaDesk is closed-source; its
source lives in a private repository.

## What is in a release

| Platform | GaiaDesk app | Viewer only | QuickSupport (no install) |
|---|---|---|---|
| macOS (universal: Apple silicon and Intel) | `GaiaDesk_<version>_universal.dmg` | `GaiaDesk-Viewer_<version>_universal.zip` | [`GaiaDesk-QuickSupport-macos.zip`](https://github.com/Gaia-Desk/gaiadesk-releases/releases/latest/download/GaiaDesk-QuickSupport-macos.zip) |
| Windows x64 | `GaiaDesk_<version>_x64-setup.exe` (all users) or `GaiaDesk_<version>_x64-user-setup.exe` (current user) | `GaiaDesk-Viewer_<version>_x64.exe` | [`GaiaDesk-QuickSupport.exe`](https://github.com/Gaia-Desk/gaiadesk-releases/releases/latest/download/GaiaDesk-QuickSupport.exe) |
| Linux x64 | `.deb`, `.rpm`, `.AppImage` (`amd64` / `x86_64`) | the same, named `GaiaDesk-Viewer…` | [`GaiaDesk-QuickSupport-x86_64.AppImage`](https://github.com/Gaia-Desk/gaiadesk-releases/releases/latest/download/GaiaDesk-QuickSupport-x86_64.AppImage) |
| Linux arm64 | `.deb`, `.rpm`, `.AppImage` (`arm64` / `aarch64`) | the same, named `GaiaDesk-Viewer…` | [`GaiaDesk-QuickSupport-aarch64.AppImage`](https://github.com/Gaia-Desk/gaiadesk-releases/releases/latest/download/GaiaDesk-QuickSupport-aarch64.AppImage) |

- **GaiaDesk** is the full app: control other computers and let this one be
  reached, including unattended access.
- **GaiaDesk Viewer** only controls other computers.
- **QuickSupport** runs without installing, for one-off remote support
  sessions.

The installers carry the version in their file name, so get them from the
[latest release page](https://github.com/Gaia-Desk/gaiadesk-releases/releases/latest)
or [gaiadesk.net/download](https://gaiadesk.net/download).

### Command line (`gaiadesk-cli`)

The CLI binaries have stable names, so these links always fetch the latest
release:

| Platform | Archive | Checksum |
|---|---|---|
| macOS, Apple silicon | [`gaiadesk-cli-darwin-arm64.tar.gz`](https://github.com/Gaia-Desk/gaiadesk-releases/releases/latest/download/gaiadesk-cli-darwin-arm64.tar.gz) | [`.sha256`](https://github.com/Gaia-Desk/gaiadesk-releases/releases/latest/download/gaiadesk-cli-darwin-arm64.tar.gz.sha256) |
| macOS, Intel | [`gaiadesk-cli-darwin-x64.tar.gz`](https://github.com/Gaia-Desk/gaiadesk-releases/releases/latest/download/gaiadesk-cli-darwin-x64.tar.gz) | [`.sha256`](https://github.com/Gaia-Desk/gaiadesk-releases/releases/latest/download/gaiadesk-cli-darwin-x64.tar.gz.sha256) |
| Linux x64 (glibc) | [`gaiadesk-cli-linux-x64.tar.gz`](https://github.com/Gaia-Desk/gaiadesk-releases/releases/latest/download/gaiadesk-cli-linux-x64.tar.gz) | [`.sha256`](https://github.com/Gaia-Desk/gaiadesk-releases/releases/latest/download/gaiadesk-cli-linux-x64.tar.gz.sha256) |
| Linux arm64 (glibc) | [`gaiadesk-cli-linux-arm64.tar.gz`](https://github.com/Gaia-Desk/gaiadesk-releases/releases/latest/download/gaiadesk-cli-linux-arm64.tar.gz) | [`.sha256`](https://github.com/Gaia-Desk/gaiadesk-releases/releases/latest/download/gaiadesk-cli-linux-arm64.tar.gz.sha256) |
| Windows x64 | [`gaiadesk-cli-windows-x64.zip`](https://github.com/Gaia-Desk/gaiadesk-releases/releases/latest/download/gaiadesk-cli-windows-x64.zip) | [`.sha256`](https://github.com/Gaia-Desk/gaiadesk-releases/releases/latest/download/gaiadesk-cli-windows-x64.zip.sha256) |
| Windows arm64 | [`gaiadesk-cli-windows-arm64.zip`](https://github.com/Gaia-Desk/gaiadesk-releases/releases/latest/download/gaiadesk-cli-windows-arm64.zip) | [`.sha256`](https://github.com/Gaia-Desk/gaiadesk-releases/releases/latest/download/gaiadesk-cli-windows-arm64.zip.sha256) |

Each also exists under a versioned name, `gaiadesk-cli-<version>-<os>-<arch>`.
Easier ways to install it: `npm install -g @gaiadesk/cli`
([npm](https://www.npmjs.com/package/@gaiadesk/cli)) or
`brew install gaia-desk/tap/gaiadesk`
([Homebrew tap](https://github.com/Gaia-Desk/homebrew-tap)). Docs and install
scripts: [Gaia-Desk/gaiadesk-cli](https://github.com/Gaia-Desk/gaiadesk-cli).

## Verifying downloads

- **`.sha256`** (CLI archives): the SHA-256 and file name, for
  `sha256sum -c` (`shasum -a 256 -c` on macOS).
- **`.sig`**: the auto-updater's signatures. The GaiaDesk app checks them
  before it installs an update; you do not need them for a manual download.
- **`latest.json`**: the auto-updater's manifest.
- The macOS app is signed and notarized by Apple.

## Links

- [gaiadesk.net](https://gaiadesk.net) · [Download](https://gaiadesk.net/download) · [Docs](https://gaiadesk.net/docs)
- [Getting started](https://gaiadesk.net/docs/getting-started) ·
  [Connecting](https://gaiadesk.net/docs/connecting) ·
  [Unattended access](https://gaiadesk.net/docs/unattended-access) ·
  [Enterprise deployment](https://gaiadesk.net/docs/enterprise-deployment) ·
  [Security](https://gaiadesk.net/docs/security)
- For AI agents: [gaiadesk-mcp](https://github.com/Gaia-Desk/gaiadesk-mcp) ·
  [The CLI for agents](https://gaiadesk.net/docs/cli-for-agents)
- [All GaiaDesk repositories](https://github.com/Gaia-Desk)

Help: [support@gaiadesk.net](mailto:support@gaiadesk.net) · Security reports:
[security@gaiadesk.net](mailto:security@gaiadesk.net)
