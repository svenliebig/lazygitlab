# ADR-004 — Split-Panel Layout as Primary MR View

| Field | Value |
|-------|-------|
| Status | Accepted |
| Date | 2026-04 |
| Deciders | Project team |

## Context

When viewing a list of merge requests, the user needs to see both the list and the pipeline status for the currently highlighted MR. Two layout approaches were considered:

1. **Sequential navigation** — list view and detail view are separate full-screen views; Enter navigates from list to detail, Esc returns.
2. **Split panel** — list and detail are shown side by side; navigating the list instantly updates the pipeline detail panel on the right.

## Decision

Use a split-panel layout for the MR list view: the left panel (~40% width) shows the scrollable MR list, and the right panel (~60% width) shows the pipeline details of the currently highlighted MR.

Keyboard focus can be moved to the right panel with Enter (for scrolling long pipeline output), and returned to the left panel with Esc. All MR actions (copy URL, open browser) are available regardless of which panel has focus.

## Rationale

**Core workflow is overview, not detail:**
The primary use case for lazygitlab is a quick status check: "which of my MRs has a failing pipeline?" The split-panel layout answers this question without any navigation — the user sees the list on the left and the pipeline status on the right simultaneously.

**Faster information consumption:**
The user can scan the MR list while the right panel automatically updates to show each MR's pipeline status. No back-and-forth navigation is required.

**Actions available from the list:**
Because `currentMR` is always set to the highlighted MR in the list, all action keys (`y`, `o`) work immediately without needing to "enter" the MR first.

**Familiar pattern:**
lazygit, the UX inspiration for lazygitlab, uses an identical split-panel approach for commits, branches, and files.

## Implementation

The split is implemented inside `MRListModel` as a composite of two Bubble Tea components:
- **Left:** `bubbles/list.Model` showing MR summaries
- **Right:** `bubbles/viewport.Model` showing pipeline details

Width ratio: `leftContent = total * 2/5`, `rightContent = total - left - 1` (1 char for the divider border).

`focusRight bool` tracks which panel receives keyboard input. The active panel is indicated by a highlighted border colour.

When the list cursor moves, the right panel content is rebuilt via `buildPipelineDetail()` and the viewport is scrolled to the top.

## Consequences

- `MRListModel` manages two child components and a focus state, making it more complex than a simple list wrapper
- The right panel width must be recalculated and re-rendered whenever the terminal is resized
- The split ratio (40/60) is hardcoded — not user-configurable at this stage
- Pipeline fetches are triggered by cursor movement, requiring debouncing (see TD-01 in risk documentation)
