# 1. Introduction and Goals

## What is lazygitlab?

lazygitlab is a terminal user interface (TUI) tool for minimal, focused interaction with GitLab. It gives developers fast access to their open merge requests and the pipeline status associated with them — without leaving the terminal or opening a browser.

The tool is inspired by [lazygit](https://github.com/jesseduffield/lazygit) in look, feel, and interaction model: a full-screen TUI with keyboard-driven navigation, context-aware action menus, and a split-panel layout.

## Requirements Overview

| ID | Requirement |
|----|-------------|
| R-01 | Authenticate against a GitLab instance using a URL and Personal Access Token |
| R-02 | Credentials can be provided via CLI flags, environment variables, or a config file |
| R-03 | List open merge requests created by the current user |
| R-04 | Show merge request details (title, target branch, author, created date) |
| R-05 | Show the pipeline status associated with each merge request (running, success, failed, pending, canceled) |
| R-06 | Open a merge request in the system browser |
| R-07 | Copy the merge request URL to the clipboard |
| R-08 | Refresh the merge request list on demand |
| R-09 | All interaction through keyboard shortcuts — no mouse required |
| R-10 | Navigation via arrow keys and vim-style keys (`h`/`j`/`k`/`l`) |

## Quality Goals

| Priority | Quality Goal | Motivation |
|----------|-------------|------------|
| 1 | **Responsiveness** | The TUI must never block on I/O. All network calls are asynchronous. |
| 2 | **Simplicity** | Minimal surface area. Only the information a developer needs during their daily workflow. No feature bloat. |
| 3 | **Discoverability** | Every available action is visible in the status bar. Users should not need to memorize shortcuts. |
| 4 | **Portability** | Runs on macOS, Linux, and Windows without modification. |
| 5 | **Privacy** | No telemetry. Credentials stored locally with secure file permissions. |

## Stakeholders

| Role | Interest |
|------|---------|
| Developer (primary user) | Fast GitLab MR overview during development without context switching to the browser |
| Team Lead | Pipeline status at a glance during code review or standups |
| Security-conscious team | Credentials stored locally, no third-party cloud services beyond GitLab itself |
