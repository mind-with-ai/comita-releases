# Comita for macOS — Public Releases

**Leave the noise to the background. Keep your thinking whole.**

Comita is a local-first multi-agent studio for macOS. It coordinates the local coding agents and subscriptions you already trust—including **Claude Code**, **Codex**, **Antigravity**, **OpenCode**, and **Pi**—inside isolated Git worktrees with zero compute markup.

- **Official Website**: [comita.im](https://comita.im)
- **Releases & Changelog**: [GitHub Releases](https://github.com/mind-with-ai/comita-releases/releases) · [comita.im/changelog](https://comita.im/changelog)
- **Privacy & Telemetry Disclosure**: [comita.im/telemetry](https://comita.im/telemetry)

---

## System Requirements & Prerequisites

Before installing Comita, make sure your Mac meets both requirements below:

1. **macOS 13 (Ventura) or later · Apple Silicon (`arm64`)**
   - Intel (`x86_64`) Macs are not supported.
2. **At least one supported local coding agent installed and signed in**
   - Comita runs strictly local-first and does **not** bundle or resell model compute. You bring your own existing local agent CLI and subscription.
   - Supported coding agents: **Claude Code**, **Codex**, **Antigravity**, **OpenCode**, and **Pi**.
   - Make sure at least one of them is installed, reachable in your shell `PATH`, and already authenticated before starting your first project in Comita.

---

## Installation

### Option 1: macOS Desktop App (`.dmg`, Recommended)

1. Download the latest signed & Apple-notarized `.dmg` from [comita.im/download](https://comita.im/download) or [GitHub Releases](https://github.com/mind-with-ai/comita-releases/releases/latest).
2. Open the downloaded `Comita-*.dmg` and drag **Comita.app** into `/Applications`.
3. Launch **Comita** from `/Applications` or Spotlight.

### Option 2: CLI (`install.sh`)

Install the single-binary `comita` CLI (with embedded local web studio and automatic SHA-256 verification):

```sh
curl -fsSL https://github.com/mind-with-ai/comita-releases/releases/latest/download/install.sh | sh
```

By default, this installs `comita` to `~/.local/bin/comita` (override with `COMITA_INSTALL_DIR`). If `~/.local/bin` is not yet in your `PATH`, add it to `~/.zshrc`:

```sh
export PATH="$HOME/.local/bin:$PATH"
```

Quick start:

```sh
comita          # Start the local Comita studio and open it in your browser
comita .        # Register the current Git repository and jump straight in
comita status   # Check local daemon status and detected coding agents
```

---

## Upgrading

- **Desktop App**: Comita checks signed releases in this repository automatically and notifies you when a new version is available (you can also check manually in **Settings → General**, or download the latest `.dmg` and replace `/Applications/Comita.app`).
- **CLI**: Run the built-in updater, or re-run the `install.sh` command above:

```sh
comita update           # Download, verify, and install the latest stable release
comita update --check   # Check whether an update is available without installing
comita update --rollback # Roll back to the previous local binary if needed
```

---

## Privacy & Telemetry

Comita runs locally on your Mac and **never** collects or uploads your source code, diffs, prompts, conversations, file paths, or account identity.

- Optional anonymous product metrics (**Anonymous Experience Telemetry**) can be turned off at any time in **Settings → General**.
- Contextual feedback bundles are only sent when you explicitly review the disclosure and grant upload consent, or you can export a redacted `.json` bundle offline.
- Read the full field-level disclosure and opt-out guide at [comita.im/telemetry](https://comita.im/telemetry).

---

## Feedback & Support

- **Bug reports & feature requests**: Open an [Issue](https://github.com/mind-with-ai/comita-releases/issues/new/choose) (English or Chinese welcome).
  - For bugs, you may optionally attach a redacted offline diagnostic bundle exported in-app via **Feedback → Export Offline (.json)**—please review the `.json` file before posting publicly to verify it contains no sensitive information.
- **Workflows, tips & general Q&A**: Join [GitHub Discussions](https://github.com/mind-with-ai/comita-releases/discussions).
- **Direct contact & private inquiries**: [hi@comita.im](mailto:hi@comita.im)

---

## License & Distribution

Comita is **proprietary, closed-source software, free for personal and commercial use**. See [`LICENSE.txt`](./LICENSE.txt) for full terms.

This public repository distributes official signed macOS installers, release notes, and community issue tracking only.
