# 3. System Scope and Context

## Business Context

lazygitlab sits between the developer's terminal workflow and GitLab. It acts as a thin, read-focused client for the GitLab REST API, presenting merge requests and their pipeline status in the terminal.

```
┌─────────────────────────────────────────────────────────────────────┐
│                          Developer's Machine                        │
│                                                                     │
│   ┌──────────┐    keyboard/     ┌──────────────────┐               │
│   │Developer │◄────display─────►│   lazygitlab     │               │
│   └──────────┘                  └────────┬─────────┘               │
│                                          │                          │
│                        ┌─────────────────┼──────────┐              │
│                        │                             │              │
│                        ▼                             ▼              │
│              ┌──────────────────┐         ┌──────────────────┐     │
│              │    Clipboard     │         │  System Browser  │     │
│              └──────────────────┘         └──────────────────┘     │
└──────────────────────────────┬─────────────────────────────────────┘
                               │ HTTPS
                               ▼
                    ┌─────────────────────┐
                    │      GitLab         │
                    │  REST API v4        │
                    │  (Cloud or self-    │
                    │   hosted)           │
                    └─────────────────────┘
```

## External Systems

| System | Interface | Direction | Purpose |
|--------|-----------|-----------|---------|
| **GitLab** | HTTPS REST API v4 | Outbound | Fetch open merge requests and pipeline status |
| **System Clipboard** | OS API via `atotto/clipboard` | Outbound | Copy MR URL |
| **System Browser** | OS `open`/`xdg-open`/`start` | Outbound | Open MR URL in browser |
| **Filesystem** | `os.ReadFile`/`os.WriteFile` | Both | Read and write credentials config and settings |

## Technical Context

```
lazygitlab binary
│
├── stdin/stdout/stderr  ──► Terminal emulator (user interaction)
│
├── HTTPS :443           ──► gitlab.com or self-hosted GitLab instance
│
├── exec.Command("open") ──► macOS / Linux / Windows browser opener
│
└── ~/.config/lazygitlab/config.json  ──► Local filesystem
```

## Scope Boundaries

**In scope:**
- Viewing open merge requests created by the authenticated user
- Displaying pipeline status for each merge request
- Copying MR URL to clipboard
- Opening MR in the browser
- Refreshing the MR list on demand

**Explicitly out of scope:**
- Creating, editing, or merging merge requests
- Comment creation or review actions
- Issue tracking
- Repository browsing or git operations
- Multi-account or multi-workspace support
- GitLab CI/CD pipeline management beyond status display
