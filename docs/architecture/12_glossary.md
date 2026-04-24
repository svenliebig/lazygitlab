# 12. Glossary

| Term | Definition |
|------|-----------|
| **Bubble Tea** | A Go framework for building terminal user interfaces, based on the Elm Model-View-Update architecture. Used as the application framework for lazygitlab. |
| **bubbles** | A companion library to Bubble Tea providing pre-built TUI components: `list`, `viewport`, `textinput`, `spinner`, etc. |
| **Chord** | A two-key keyboard sequence used to access a sub-menu of actions. For example, `y` then `u` copies the MR URL. |
| **Command (`tea.Cmd`)** | In Bubble Tea, a function that runs asynchronously (in a goroutine) and returns a `tea.Msg`. Used for all I/O: HTTP calls, clipboard writes, file reads. |
| **Elm Architecture** | A unidirectional data-flow pattern (Model-View-Update) originating from the Elm language. State is immutable; changes happen only through messages. Bubble Tea implements this pattern in Go. |
| **Focus** | Which UI element receives keyboard input. In the split-panel view, focus is either on the left MR list or the right pipeline detail panel, tracked by `focusRight bool`. |
| **IID** | Internal ID — GitLab's per-project sequential identifier for merge requests (e.g., `!42`). Distinct from the global MR `id`. |
| **Lipgloss** | A Go library for declaring terminal styles (colours, borders, padding, alignment) using a CSS-inspired API. Used for all visual styling in lazygitlab. |
| **Merge Request (MR)** | GitLab's equivalent of a pull request — a request to merge a source branch into a target branch in a GitLab project. |
| **Modal** | An overlay rendered on top of the current view. In lazygitlab, modals are used for authentication, help, copy actions, and settings. Only one modal can be active at a time. |
| **Model** | In Bubble Tea, the immutable struct holding all application state at a given point in time. In lazygitlab, `tui.Model` is the root model. |
| **Message (`tea.Msg`)** | An event in the Bubble Tea event loop. Can be a key press, window resize, or the result of an async command. The `Update` function receives messages and returns a new model and optional command. |
| **PAT** | Personal Access Token — a GitLab-issued token used to authenticate API calls. Requires at minimum `read_api` scope. |
| **Pipeline** | A GitLab CI/CD pipeline associated with a commit. Each merge request may have one or more pipelines. Pipeline status values include: `running`, `success`, `failed`, `pending`, `canceled`, `skipped`, `manual`. |
| **`PRIVATE-TOKEN`** | The HTTP request header used to pass a GitLab Personal Access Token. Example: `PRIVATE-TOKEN: glpat-xxxxxxxxxxxxxxxxxxxx`. |
| **Split-panel** | A layout where the screen is divided vertically into two panels — a list on the left and details on the right — allowing the user to browse and read simultaneously. Inspired by lazygit's panel layout. |
| **Status bar** | The bottom row of the TUI showing context-aware keyboard shortcut hints. Updated by `renderStatusBar()` based on the current view state, modal state, and pending chord key. |
| **TEA** | The Elm Architecture as implemented in Go by Bubble Tea: **T**he **E**lm **A**rchitecture. |
| **Viewport** | A `bubbles` component that renders a portion of a long text string with scroll support. Used for pipeline details. |
| **viewState** | An enum in the root model tracking which full-screen view is currently displayed: `viewHome` or `viewMRList`. |
| **modalState** | An enum in the root model tracking which modal overlay is currently active: `modalNone`, `modalAuth`, `modalHelp`, `modalCopy`, or `modalSettings`. |
| **XDG** | The [XDG Base Directory Specification](https://specifications.freedesktop.org/basedir-spec/basedir-spec-latest.html), a Linux standard for where user configuration, data, and cache files should be stored. lazygitlab follows XDG for its config file location. |
