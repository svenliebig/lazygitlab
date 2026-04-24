# lazygitlab

A minimal terminal user interface (TUI) for GitLab — view your open merge requests and their pipeline status without leaving the terminal.

Inspired by [lazygit](https://github.com/jesseduffield/lazygit) in look, feel, and interaction model.

## Features

- View all open merge requests created by you
- See pipeline status for each merge request at a glance
- Keyboard-driven navigation (vim-style `h`/`j`/`k`/`l` + arrow keys)
- Open a merge request in the browser
- Copy the merge request URL to the clipboard
- Themeable UI with predefined and custom themes

## Installation

### Manual

Download the latest release for your platform from the [releases page](https://github.com/svenliebig/lazygitlab/releases), extract the archive, and move the binary to a directory in your `PATH`:

```sh
# Example for macOS arm64
curl -L https://github.com/svenliebig/lazygitlab/releases/latest/download/lazygitlab_<version>_darwin_arm64.tar.gz | tar xz
mv lazygitlab /usr/local/bin/
```

### From source

```sh
go install github.com/svenliebig/lazygitlab@latest
# — or —
go build -o lazygitlab . && mv lazygitlab /usr/local/bin/
```

## Configuration

On first launch, lazygitlab prompts for your GitLab URL and a Personal Access Token with `read_api` scope. Credentials are saved to `$XDG_CONFIG_HOME/lazygitlab/config.json` (default: `~/.config/lazygitlab/config.json`).

You can also provide credentials via environment variables or CLI flags — see [Authentication](./docs/features/AUTHENTICATION.md) for details.

## Usage

```sh
lazygitlab
```

| Key | Action |
|-----|--------|
| `j` / `↓` | Move down |
| `k` / `↑` | Move up |
| `enter` | Focus pipeline detail panel |
| `esc` | Back / close |
| `o` | Open MR in browser |
| `y` | Copy MR URL |
| `r` | Refresh MR list |
| `s` | Settings |
| `?` | Help |
| `q` / `ctrl+c` | Quit |

## Documentation

- [Architecture](./docs/architecture/README.md)
- [Authentication](./docs/features/AUTHENTICATION.md)
- [User Experience](./docs/features/UX.md)
- [Technology Stack](./docs/technology/STACK.md)
