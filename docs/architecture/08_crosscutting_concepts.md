# 8. Cross-cutting Concepts

## Error Handling

All errors are propagated to the root model via the `shared.ErrMsg` message type. Components never crash the application on error; they return an `ErrMsg` from their `tea.Cmd` closure.

```go
// Pattern used consistently across all async commands:
return func() tea.Msg {
    result, err := someOperation()
    if err != nil {
        return shared.ErrMsg{Err: fmt.Errorf("context: %w", err)}
    }
    return SomeSuccessMsg{Data: result}
}
```

The root model's `Update` function catches `ErrMsg` and sets `m.err`, which is rendered in the content area. The user can then dismiss or navigate away.

HTTP errors include the response status code and body to aid debugging:
```go
if resp.StatusCode != http.StatusOK {
    body, _ := io.ReadAll(resp.Body)
    return nil, fmt.Errorf("unexpected status %d: %s", resp.StatusCode, string(body))
}
```

---

## Async I/O Pattern

All operations that involve I/O (HTTP, local file system) are executed as `tea.Cmd` functions — closures that run in a goroutine managed by the Bubble Tea runtime. The UI remains interactive during any pending operation.

Loading states are indicated via `m.loading = true`, which renders a spinner in the content area.

The rule: **`Update()` is always synchronous and side-effect-free. I/O belongs in commands.**

---

## Context and Cancellation

All I/O operations accept a `context.Context`:

```go
func (c *Client) ListOpenMRs(ctx context.Context) ([]MergeRequest, error)
func (c *Client) GetMRPipelines(ctx context.Context, projectID int, mrIID int) ([]Pipeline, error)
```

Commands create a `context.Background()` at the call site. This provides a hook for future cancellation without changing function signatures.

---

## Styling and Theming

All visual styles are defined centrally in `internal/tui/shared/styles.go` as exported `lipgloss.Style` variables. No inline style literals exist outside this file.

Styles are **dynamic**: `RefreshStyles()` rebuilds all variables from `theme.Current`. The function is called once at startup (via `init()`) and again whenever the user selects a new theme.

**Theme struct fields** (defined in `internal/theme`):

| Field | Default (`default` theme) | Use |
|-------|---------------------------|-----|
| `primary` | `#7C3AED` | Headings, key hints, focused borders |
| `success` | `#10B981` | Pipeline success status |
| `error` | `#EF4444` | Pipeline failed status, error messages |
| `muted` | `#9CA3AF` | Labels, separators, pending/canceled status |
| `bg` | `#1F2937` | Modal backgrounds |
| `surface` | `#374151` | Status bar background |
| `text` | `#F9FAFB` | Primary text |
| `subtext` | `#D1D5DB` | Secondary text (status bar) |
| `border` | `#4B5563` | Inactive panel borders |
| `focus` | `#7C3AED` | Active panel borders |

**Predefined themes:** `default`, `dracula`, `nord`, `catppuccin-mocha`, `catppuccin-macchiato`, `catppuccin-frappe`, `catppuccin-latte`.

**Custom themes** can be added to `~/.config/lazygitlab/themes.json` as a JSON array of `Theme` objects. They appear after the predefined themes in the settings modal.

---

## Keyboard Handling

Key constants are defined in `internal/tui/shared/keys.go` and referenced by name throughout the codebase to avoid magic strings.

**Dispatch order in `handleKey()`:**

1. `ctrl+c` — unconditional quit
2. If any modal is active — delegate to modal (`updateActiveChild`)
3. `esc` — contextual back/close (checks focus state, modal state)
4. Chord resolution (e.g., `pendingKey == "y"` + new key)
5. Global key switch (`r`, `?`, `q`, `y`, `o`, `s`)
6. Delegate to active view

This ordering ensures that:
- Modals always intercept input first
- `esc` always works as a cancel/back
- Global shortcuts don't fire inside a modal

**Chord system:**

Two-key sequences are implemented via `pendingKey string` in the root model:

```
Press "y" → pendingKey = "y", open copy modal
Press "u" → if pendingKey == "y": copy URL; pendingKey = ""
Press "esc" → pendingKey = ""; close modal
```

---

## Status Bar

The status bar (`renderStatusBar()`) is the primary discoverability mechanism. Its content adapts to the current application state:

| State | Shown hints |
|-------|-------------|
| Home | `r:refresh  s:settings  ?:help  q:quit` |
| MR list, left focus | `r:refresh  s:settings  ?:help  q:quit  enter:focus detail  [action keys if MR selected]` |
| MR list, right focus | `j/k:scroll  esc:back  [action keys]` |
| Copy chord active | `u:url  esc:cancel` |

Action keys (`o:open  y:copy`) appear whenever `currentMR != nil`.

---

## Config Persistence

All persistent files live in `$XDG_CONFIG_HOME/lazygitlab/` (default `~/.config/lazygitlab/`). Every writer follows the same pattern: `os.MkdirAll(dir, 0700)` then `os.WriteFile(path, data, 0600)`. This ensures:
- Directory is created if absent
- Only the owning user can read or write the files

| File | Package | Contents |
|------|---------|---------|
| `config.json` | `internal/config` | GitLab credentials (URL, token) |
| `settings.json` | `internal/settings` | User preferences (`activeTheme`) |
| `themes.json` | `internal/theme` | Optional array of custom `Theme` objects |

All files use `encoding/json` with `json.MarshalIndent`. Unknown fields are ignored on read.

---

## Testing Strategy

The project uses Go's standard `testing` package. Key test patterns:

- **`internal/config`**: Table-driven tests using `t.Setenv()` to isolate environment variables, with `t.TempDir()` to avoid touching the real config file.
- **`internal/gitlab`**: `httptest.NewServer` creates an in-process HTTP server. Tests verify both the correct request format (method, auth header, query params) and correct response parsing.
- **`internal/tui`**: Smoke tests that instantiate the root model and simulate `WindowSizeMsg` and key presses, catching panics and verifying non-empty output without a real terminal.

No mocking framework is used; test doubles are achieved via `httptest` or by passing `nil` for optional dependencies (e.g., `gitlabClient = nil` to test the auth-required state).
