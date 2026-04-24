# ADR-007 — Shared Messages Package to Prevent Circular Imports

| Field | Value |
|-------|-------|
| Status | Accepted |
| Date | 2026-04 |
| Deciders | Project team |

## Context

In a Bubble Tea application, modals and views emit `tea.Msg` values that are caught by the root model in `app.go`. Both modals and views need to reference these message types. At the same time, `app.go` imports both the `views` and `modals` packages.

If message types are defined in `modals/`, then `app.go` depends on `modals/`, and if `views/` also needs to emit those messages it would need to import `modals/` — creating a coupling between sibling packages. If message types are defined in `app.go` itself (i.e., in `tui/`), then views and modals must import `tui/`, which imports them — a circular dependency.

## Decision

Define all `tea.Msg` types in a dedicated `internal/tui/shared/` package. Both `tui/views` and `tui/modals` import `tui/shared`. The root model (`tui/app.go`) also imports `tui/shared`. `tui/shared` imports nothing from the `tui` tree.

```
tui/app.go
  ├── imports tui/shared
  ├── imports tui/views    (which imports tui/shared)
  └── imports tui/modals   (which imports tui/shared)

tui/shared
  └── imports nothing from tui/
```

## Rationale

**No circular imports:**
`tui/shared` is a leaf package with no upward dependencies. The import graph is a DAG.

**Single source of truth:**
All domain event types (`AuthCompletedMsg`, `MRListLoadedMsg`, `PipelinesLoadedMsg`, `CopyActionMsg`, `ThemeSelectedMsg`, `ErrMsg`, `CloseModalMsg`) are defined in one place. Adding a new event means editing one file.

**Shared styles and keys:**
`tui/shared` also houses `styles.go` (lipgloss styles) and `keys.go` (key constants), which both views and modals need. Grouping these in the same shared package keeps the convention consistent.

## Consequences

- Every new `tea.Msg` type must be added to `internal/tui/shared/messages.go`, not defined inline in a view or modal
- `tui/shared` must not import from `tui/views`, `tui/modals`, or `tui/app` (enforced by Go's import cycle detection)
- New developers must know to look in `tui/shared` for message type definitions
