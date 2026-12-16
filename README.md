# Ellyseum Claude Code Plugins

[![sync-plugins](https://github.com/ellyseum/claude-plugins/actions/workflows/sync-plugins.yml/badge.svg)](https://github.com/ellyseum/claude-plugins/actions/workflows/sync-plugins.yml)
[![quality](https://github.com/ellyseum/claude-plugins/actions/workflows/quality.yml/badge.svg)](https://github.com/ellyseum/claude-plugins/actions/workflows/quality.yml)
[![License: MIT](https://img.shields.io/github/license/ellyseum/claude-plugins)](LICENSE)

A Claude Code plugin marketplace by [Ellyseum](https://ellyseum.dev). Each plugin lives in its own repository and is pinned here as a git submodule; a nightly workflow advances the pins.

## Installation

```bash
# Add this marketplace
claude plugin marketplace add ellyseum/claude-plugins

# Install individual plugins
claude plugin install claude-vision
claude plugin install claude-vault
claude plugin install claude-brain-surgery
```

## Plugins

### claude-vision

[![GitHub](https://img.shields.io/badge/repo-claude--vision-181717?logo=github)](https://github.com/ellyseum/claude-vision)

Visual context skills for Claude Code — clipboard, screenshots, video analysis, and image search.

**Skills:**
- `/clipboard` — Read clipboard contents (text or image)
- `/screenshot` — Analyze the latest screenshot
- `/video` — Analyze video files by extracting frames
- `/imagesearch` — Search the web for images and analyze them visually

---

### claude-vault

[![GitHub](https://img.shields.io/badge/repo-claude--vault-181717?logo=github)](https://github.com/ellyseum/claude-vault)

Secure secrets handling for Claude Code — run API calls without exposing keys in session logs.

**Skills:**
- `/secrets` — Execute commands requiring API keys securely

---

### claude-brain-surgery

[![GitHub](https://img.shields.io/badge/repo-claude--brain--surgery-181717?logo=github)](https://github.com/ellyseum/claude-brain-surgery)

Externalizes Claude's auto-memory into your project directory, so it is git-committable, portable and collaboratively editable.

## Layout

| Path | Contents |
|------|----------|
| `.claude-plugin/marketplace.json` | Marketplace manifest listing the plugins |
| `plugins/<name>` | One git submodule per plugin |
| `.github/workflows/sync-plugins.yml` | Nightly submodule update, commits advanced pins to `main` |
| `.github/workflows/quality.yml` | actionlint and manifest validation |

## License

MIT, see [LICENSE](LICENSE).

By [Ellyseum](https://github.com/ellyseum). This repository does not accept outside contributions; issues are welcome.
