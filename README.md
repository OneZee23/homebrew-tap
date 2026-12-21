# OneZee23 Homebrew Tap

Official Homebrew tap for [Track (Trk)](https://github.com/OneZee23/track) — a local-first macOS & self-hosted Kanban board in pure Rust with a built-in MCP server for AI agents.

## Install macOS App (Apple Silicon)

```bash
brew tap OneZee23/tap
brew install --cask track
```

This installs `/Applications/Track.app` and links `trk` into your `PATH`.

> **First launch (unsigned open-source build):** On first launch, macOS Gatekeeper may block the app. Open **System Settings → Privacy & Security** and click **Open Anyway**.

## Install Headless CLI / MCP Server Only

```bash
brew tap OneZee23/tap
brew install OneZee23/tap/trk
```

> Note: Install either the `track` cask **or** the `trk` formula — both provide the `trk` CLI binary.
