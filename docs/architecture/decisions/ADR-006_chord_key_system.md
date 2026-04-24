# ADR-006 — Two-Key Chord System for Sub-actions

| Field | Value |
|-------|-------|
| Status | Accepted |
| Date | 2026-04 |
| Deciders | Project team |

## Context

Some actions in lazygitlab operate on sub-variants (e.g., "copy" can mean "copy URL"). Each sub-action needs a key binding. Two approaches were considered:

1. **Flat key bindings** — each sub-action gets its own unique top-level key. The copy URL action gets a dedicated key.
2. **Modal chord system** — a top-level key opens a modal (or sub-menu), and a second key selects the specific sub-action.

## Decision

Use a two-key chord system. The first key opens a visual sub-menu modal; the second key confirms the specific action.

Example:
```
y → opens "copy" modal showing "u — Copy MR URL"
y → u → copies the MR URL, closes modal
esc → cancels chord, closes modal
```

## Rationale

**Discoverability:**
The modal makes available actions visible without requiring the user to remember all key bindings. Users unfamiliar with the tool see the options in the modal.

**Namespace expansion:**
As new sub-actions are added (e.g., "copy title", "copy branch name"), the chord modal grows without requiring new top-level keys or conflicts.

**Consistency with lazygit and lazyjira:**
The same chord pattern is used by lazygit (e.g., `c` for commit sub-menu) and by lazyjira, making the pattern familiar to users of those tools.

**Modal navigation:**
The sub-menu modals support cursor navigation (`j`/`k`, Enter) as well as direct shortcut keys, following the UX conventions documented in `docs/features/UX.md`.

## Alternatives Considered

| Alternative | Reason not chosen |
|-------------|------------------|
| **Flat key bindings** | Pollutes the top-level key namespace; harder to discover without a separate help screen |
| **Arrow-key menus** | Slower to use for experienced users; chords are faster for a small set of options |

## Consequences

- `pendingKey string` in the root model tracks the first key of a chord in progress
- `esc` always cancels a pending chord and closes the modal
- No sub-action shortcut key inside a modal may conflict with navigation keys (`h`, `j`, `k`, `l`)
- Each chord-triggering key opens a corresponding modal that emits a typed action message back to the root model
