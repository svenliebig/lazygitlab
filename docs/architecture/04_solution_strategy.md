# 4. Solution Strategy

## Fundamental Decisions

### 1. Elm Architecture via Bubble Tea

The application is built on the [Bubble Tea](https://github.com/charmbracelet/bubbletea) framework, which implements the Elm Model-View-Update (MVU) pattern in Go. This is the same architectural approach used by lazygit-inspired TUI tools.

**Consequences:**
- All UI state lives in a single immutable `Model` struct
- UI changes happen only through `Update(msg) → (Model, Cmd)` — pure functions
- All I/O happens in `Cmd` closures (goroutines managed by the runtime), keeping `Update` side-effect-free
- Reasoning about application state is straightforward: given a model and a message, the next state is deterministic

### 2. State Machine for Navigation

Navigation between screens and modals is modelled as two explicit finite state machines in the root model:

- `viewState`: `Home → MRList`
- `modalState`: `None | Auth | Help | Copy | Settings`

Modals are always rendered as overlays on top of the current view. Only one modal can be active at a time. This approach avoids a stack-based navigation model and keeps state transitions predictable.

### 3. Split-Panel Layout for MR Browsing

The MR list uses a lazygit-style split panel (~40% list / ~60% detail) rather than separate screens. The left panel shows the list of open merge requests; the right panel shows the pipeline status and details for the currently highlighted MR. This allows the user to browse MRs and inspect pipeline state simultaneously, without additional keystrokes.

### 4. No External GitLab SDK

GitLab REST API v4 calls are made directly using Go's `net/http`. The small number of endpoints needed (list MRs, get pipelines per MR) does not justify the complexity and dependency overhead of a full SDK.

### 5. Config Resolution Chain

Credentials are resolved in a three-level priority order: CLI flags override environment variables, which override the config file. If no credentials exist, the user is prompted in an auth modal on first launch.

## Technology Choices

| Concern | Choice | Reason |
|---------|--------|--------|
| TUI framework | [Bubble Tea](https://github.com/charmbracelet/bubbletea) | Elm architecture, active community, Charm ecosystem |
| Styling | [Lipgloss](https://github.com/charmbracelet/lipgloss) | Declarative, composable, pairs with Bubble Tea |
| List component | [bubbles/list](https://github.com/charmbracelet/bubbles) | Free filtering, pagination, keyboard nav |
| Scrolling | [bubbles/viewport](https://github.com/charmbracelet/bubbles) | Efficient large-text scrolling |
| Text input | [bubbles/textinput](https://github.com/charmbracelet/bubbles) | Password mode, cursor, validation |
| Spinner | [bubbles/spinner](https://github.com/charmbracelet/bubbles) | Async loading feedback |
| Clipboard | [atotto/clipboard](https://github.com/atotto/clipboard) | Cross-platform (macOS, Linux, Windows) |
| HTTP | Go standard `net/http` | No dependencies, sufficient for the small API surface |
| Config | Go standard `encoding/json` | Config is simple JSON; no YAML library needed |

## How Quality Goals are Addressed

| Quality Goal | Approach |
|-------------|----------|
| Responsiveness | All I/O in `tea.Cmd` goroutines; spinner shown during loading |
| Simplicity | Direct HTTP over SDK; no router; flat state machine |
| Discoverability | Dynamic status bar shows available shortcuts for current state |
| Portability | Standard Go binary; platform-specific code isolated to `browser/open.go` |
| Privacy | Credentials stored in XDG config with `0600` permissions; no telemetry |
