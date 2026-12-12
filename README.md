<p align="center">
  <img src="media/icon.png" width="128" height="128" alt="ShipLog icon" />
</p>

<h1 align="center">ShipLog for macOS</h1>

<p align="center">
  <b>Turn your git history into release notes, and ship them everywhere in one go.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/macOS-14.0%2B%20Sonoma-black?style=flat-square&logo=apple" alt="macOS 14+" />
  <img src="https://img.shields.io/badge/Architecture-Universal%20(Apple%20Silicon%20%2B%20Intel)-orange?style=flat-square" alt="Universal" />
  <img src="https://img.shields.io/badge/Language-Swift%206-FA7343?style=flat-square&logo=swift" alt="Swift 6" />
  <img src="https://img.shields.io/badge/Security-Developer%20ID%20signed-success?style=flat-square" alt="Developer ID signed" />
</p>

<p align="center">
  <a href="https://github.com/kishorgaikwad2016/ShipLog/releases/latest/download/ShipLog.dmg">
    <img src="https://img.shields.io/badge/Download-ShipLog.dmg-blue?style=for-the-badge&logo=apple" alt="Download ShipLog" />
  </a>
</p>

---

## ⚡ Overview

Writing release notes is the chore everyone skips. **ShipLog** reads the commits since your last tag, groups them into clear notes, suggests the next version number, and publishes the release to GitHub, Slack, Discord and X, from one native Mac app.

---

## ✨ Features

### 📝 Release notes from commits
- Pick a range (last tag → `HEAD` by default).
- Commits are grouped into **Breaking Changes**, **New Features**, **Improvements** and **Bug Fixes**.
- Internal work like `chore`, `docs` and `ci` is hidden automatically.

### 🔢 Next version, suggested for you
- Follows [Conventional Commits](https://www.conventionalcommits.org): a breaking change bumps major, `feat` bumps minor, anything else bumps patch.

### ✍️ Your choice of writer
- **Ollama**: a local model on your Mac. Your code never leaves it.
- **Claude** or **OpenAI**: polished, benefit-focused writing (bring your own API key).
- **Offline engine**: needs nothing, restates your commits as clean bullets and never invents claims.

### 🚀 Publish everywhere
- **GitHub Releases**, created as drafts by default so you can review first.
- **Slack** and **Discord** announcements via webhooks.
- **X threads**, drafted and ready to post.

### 🎬 Animated diff videos
- Export a code diff as an MP4 or GIF for your release post.

---

## 📦 Installation

1. Download **[ShipLog.dmg](https://github.com/kishorgaikwad2016/ShipLog/releases/latest/download/ShipLog.dmg)** from the latest release.
2. Open the DMG and drag **ShipLog.app** to **Applications**.
3. Launch ShipLog and drop a git repository onto the welcome screen.

ShipLog uses Apple's Command Line Tools for `git`. If they're missing, ShipLog tells you; install them with `xcode-select --install`.

---

## 🔒 Privacy & Security

- **No account, no server, no analytics.** ShipLog reads your repositories locally.
- With **Ollama** or the **offline engine**, nothing leaves your Mac.
- With **Claude** or **OpenAI**, only commit messages (and short commit bodies) from the selected range are sent to write the notes. Source code and diffs are never sent.
- Publishing sends the release notes only to the services you choose.
- API keys, tokens and webhook URLs are stored in the **macOS Keychain**.
- Releases are signed with Apple Developer ID, notarized by Apple and run with the Hardened Runtime.

---

## 💻 System Requirements

- **macOS** 14.0 Sonoma or later
- **Processor**: Universal binary, native on Apple Silicon and Intel

---

## 📬 Support

- **Bugs & feature requests:** open an [issue](https://github.com/kishorgaikwad2016/ShipLog/issues).
- **Security issues:** see the [Security Policy](SECURITY.md). Please don't report them in public issues.
- **License:** [LICENSE.md](LICENSE.md)

---

<p align="center">
  Made for developers who'd rather ship than write changelogs.
</p>
