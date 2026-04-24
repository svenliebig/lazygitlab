# Stack

The technology stack aligns with [lazygit](https://github.com/jesseduffield/lazygit). It is a Go project using a TUI library for the UI.

## Language

**Go** — chosen for static single-binary builds, cross-platform support, and alignment with the lazygit ecosystem.

## TUI

| Library | Purpose |
|---------|---------|
| [Bubble Tea](https://github.com/charmbracelet/bubbletea) | TUI framework (Elm Model-View-Update architecture) |
| [Lipgloss](https://github.com/charmbracelet/lipgloss) | Terminal styling (colours, borders, padding) |
| [bubbles](https://github.com/charmbracelet/bubbles) | Pre-built TUI components: `list`, `viewport`, `textinput`, `spinner` |

## Utilities

| Library | Purpose |
|---------|---------|
| [atotto/clipboard](https://github.com/atotto/clipboard) | Cross-platform clipboard read/write |
| Go standard `net/http` | GitLab REST API v4 calls |
| Go standard `encoding/json` | Config and API response parsing |
| Go standard `os` / `os/exec` | File I/O and browser opening |

## CI/CD

| Tool | Purpose |
|------|---------|
| GitHub Actions | CI/CD runner for tests and releases |
| [Release Please](https://github.com/googleapis/release-please-action) | Automated changelog and version bumping based on conventional commits |
| [GoReleaser](https://goreleaser.com/) | Multi-platform binary builds and GitHub Release publishing |

Releases are fully automated: merging a Release Please PR to `main` builds and publishes binaries for Linux, macOS, and Windows (amd64, arm64).
