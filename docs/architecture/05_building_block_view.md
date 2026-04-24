# 5. Building Block View

## Level 1 — Top-level Packages

```
┌──────────────────────────────────────────────────────────────────────┐
│                           lazygitlab                                 │
│                                                                      │
│  ┌────────┐  ┌──────────┐  ┌──────────┐  ┌────────┐  ┌──────────┐  │
│  │ config │  │  gitlab  │  │   tui    │  │ theme  │  │ settings │  │
│  └────────┘  └──────────┘  └──────────┘  └────────┘  └──────────┘  │
│                                                                      │
│  ┌───────────┐  ┌──────────┐                                        │
│  │ clipboard │  │ browser  │                                        │
│  └───────────┘  └──────────┘                                        │
│                                                                      │
│  main.go — composition root                                          │
└──────────────────────────────────────────────────────────────────────┘
```

### main.go — Composition Root

Parses CLI flags, loads config, loads settings, loads custom themes, applies the saved theme, constructs a `gitlab.Client` if credentials are available, and hands everything to `tui.New()` before starting the Bubble Tea event loop.

### internal/config

Responsible for the full credential resolution chain: config file → environment variables → CLI flags (each level overrides the previous). Owns the JSON schema for `~/.config/lazygitlab/config.json` and the `IsComplete()` check.

### internal/gitlab

Stateless HTTP client for the GitLab REST API v4. Encapsulates authentication (Personal Access Token via `PRIVATE-TOKEN` header), JSON parsing, and error mapping. Exposes two operations: listing open MRs for the authenticated user and fetching the pipeline status for a given MR. Has no knowledge of the TUI.

### internal/theme

Owns the `Theme` struct, the list of predefined themes, the `Current` global variable, `SetTheme()`, and `LoadCustom()` which reads user-defined themes from `~/.config/lazygitlab/themes.json`. Has no knowledge of the TUI. Used by `shared.RefreshStyles()` to rebuild all lipgloss styles when the theme changes.

### internal/settings

Owns the `Settings` struct (`ActiveTheme string`) and `Load()`/`Save()` backed by `~/.config/lazygitlab/settings.json`. Follows the same XDG path convention as `config`. Has no knowledge of the TUI.

### internal/clipboard

Thin wrapper around `atotto/clipboard` for cross-platform clipboard writes.

### internal/browser

OS-agnostic URL opener (`open` on macOS, `xdg-open` on Linux, `start` on Windows).

---

## Level 2 — TUI Package

```
internal/tui/
│
├── app.go                  Root model (state machine, message router)
│
├── shared/
│   ├── messages.go         All tea.Msg types (domain events)
│   ├── keys.go             Key constants
│   └── styles.go           Lipgloss styles rebuilt by RefreshStyles() from theme.Current
│
├── views/
│   ├── home.go             Home/landing screen (stateless)
│   └── mr_list.go          Split-panel: MR list (left) + pipeline detail (right)
│
└── modals/
    ├── modal.go            Wrap() helper — renders any modal in a styled box
    ├── auth_modal.go       First-run credential entry (2 textinput fields: URL + token)
    ├── help_modal.go       Keyboard shortcut reference overlay
    ├── copy_modal.go       "y" sub-menu: copy MR URL
    └── settings_modal.go   "s" settings screen: theme selector
```

### Root Model (`app.go`)

The root model holds the complete application state and routes every message to the correct child. It is the only component that knows about all other components.

**Responsibilities:**
- Owns `viewState` and `modalState` enums and their transitions
- Tracks `currentMR` (the MR all actions operate on)
- Tracks `allMRs` (raw API results) for the list
- Dispatches keyboard input: modal-first, then chord resolution, then global keys, then active view
- Fires async commands (`tea.Cmd`) for all I/O operations
- Renders header, content area, status bar, and modal overlay

**Does NOT:**
- Know the internal structure of any modal or view
- Perform I/O directly
- Contain rendering logic for views or modals

### Views

Each view implements `Init() tea.Cmd`, `Update(tea.Msg) (tea.Model, tea.Cmd)`, and `View() string`.

| View | Description |
|------|-------------|
| `HomeModel` | Static welcome screen shown before the first MR list load. No state. |
| `MRListModel` | Split-panel view. Manages a `bubbles/list` on the left and a `bubbles/viewport` on the right. Tracks `focusRight bool` to route keyboard input. Exposes `CurrentMR()`, `IsFocusRight()`, `BlurRight()` for root model coordination. |

### Modals

Each modal emits one of the message types in `shared/messages.go` when closed or when an action is confirmed.

| Modal | Emits |
|-------|-------|
| `AuthModal` | `AuthCompletedMsg` or `CloseModalMsg` |
| `HelpModal` | `CloseModalMsg` |
| `CopyModal` | `CopyActionMsg{Action}` or `CloseModalMsg` |
| `SettingsModal` | `ThemeSelectedMsg{Name}` or `CloseModalMsg` |

---

## Level 3 — MRListModel (Split Panel)

```
MRListModel
│
├── list.Model (bubbles/list)          ← left panel, ~40% width
│   └── []mrItem                       ← implements list.Item
│       ├── Title()       → "MR title text"
│       ├── Description() → "!IID · target-branch · pipeline status"
│       └── FilterValue() → "IID title target-branch"
│
├── viewport.Model (bubbles/viewport)  ← right panel, ~60% width
│   └── content = buildPipelineDetail()
│       ├── MR title + IID
│       ├── Target branch + author
│       ├── Created / updated timestamp
│       ├── Horizontal divider
│       └── Pipeline status block
│           ├── Overall status badge (color-coded)
│           └── Pipeline ref + SHA
│
└── focusRight bool
    ├── false → key events go to list.Model (j/k navigate, Enter toggles)
    └── true  → key events go to viewport.Model (j/k scroll, Esc returns)
```

**Width calculation:**
```
total width
├── left content: total × 2/5       (≈40%)
├── border:       1 char
└── right content: total - left - 1 (≈59%)
```

**Pipeline status colours:**

| Status | Colour |
|--------|--------|
| `running` | yellow (primary) |
| `success` | green (success) |
| `failed` | red (error) |
| `pending` | grey (muted) |
| `canceled` | grey (muted) |
| `skipped` | grey (muted) |
| `manual` | grey (muted) |
| (none) | grey (muted) |

---

## Package Dependency Graph

```
main
 └─► config
 └─► gitlab
 └─► settings
 └─► theme
 └─► tui/shared  (RefreshStyles called at startup)
 └─► tui/app
      └─► tui/shared
      │    └─► theme
      └─► tui/views
      │    └─► tui/shared
      │    └─► gitlab (types only)
      └─► tui/modals
      │    └─► tui/shared
      │    └─► gitlab (types only)
      │    └─► theme
      └─► config
      └─► settings
      └─► theme
      └─► gitlab
      └─► clipboard
      └─► browser
```

No circular dependencies. `tui/shared` is the only package imported by both `tui/views` and `tui/modals`, and it imports nothing from the `tui` tree itself. `theme` and `settings` are leaf packages with no dependencies on the TUI or on each other.
