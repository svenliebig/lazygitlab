# ADR-005 — Three-Level Config Resolution Chain

| Field | Value |
|-------|-------|
| Status | Accepted |
| Date | 2026-04 |
| Deciders | Project team |

## Context

lazygitlab needs a GitLab URL and a Personal Access Token to function. These credentials must be accessible in multiple contexts: interactive use, scripted/automated environments, and shared machines where per-user config files are appropriate.

## Decision

Credentials are resolved using a three-level priority chain, where each level overrides the previous:

1. **Config file** — `$XDG_CONFIG_HOME/lazygitlab/config.json` (lowest priority)
2. **Environment variables** — `GITLAB_URL`, `GITLAB_API_TOKEN`
3. **CLI flags** — `--gitlab-url`, `--gitlab-api-token` (highest priority)

If no credentials are found at any level, the user is prompted via the auth modal on first launch, and the result is saved to the config file.

## Rationale

**Config file for interactive use:**
The typical developer sets credentials once and forgets them. The config file supports this workflow.

**Environment variables for CI/automation:**
Scripts and CI jobs can inject credentials without modifying a config file, following the [12-factor app](https://12factor.net/config) convention.

**CLI flags for one-off overrides:**
Flags allow targeting a different GitLab instance for a single session without touching the environment or config file.

**XDG compliance:**
Storing the config under `$XDG_CONFIG_HOME` follows the standard convention for user configuration on Linux and macOS, keeps the home directory clean, and allows tools like `stow` to manage dotfiles correctly.

## Implementation

`config.Load(flags)` applies the resolution chain in order:
1. Read `config.json` (if it exists)
2. Override with non-empty environment variables
3. Override with non-empty CLI flags

`config.IsComplete()` returns `true` only when both `GitlabURL` and `GitlabApiToken` are non-empty.

## Consequences

- CLI flags take precedence over environment variables — if both are set, the flag wins
- Partial overrides are allowed: a token can come from an env var while the URL comes from the config file
- The auth modal is shown only when `IsComplete()` is false after all three levels are applied
- Config file is written only when the user completes the auth modal (not on every startup)
