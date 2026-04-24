# ADR-003 — Personal Access Token Authentication

| Field | Value |
|-------|-------|
| Status | Accepted |
| Date | 2026-04 |
| Deciders | Project team |

## Context

lazygitlab must authenticate against a GitLab instance. GitLab supports multiple authentication mechanisms for API access:

- Personal Access Tokens (PAT)
- OAuth 2.0 tokens
- Deploy tokens
- Session cookies (browser-based, not suitable for CLI tools)

A CLI tool needs a mechanism that works without a browser, is simple to set up, and works for both GitLab.com and self-hosted GitLab instances.

## Decision

Use **Personal Access Tokens** passed via the `PRIVATE-TOKEN` HTTP header.

```http
GET /api/v4/merge_requests
PRIVATE-TOKEN: glpat-xxxxxxxxxxxxxxxxxxxx
```

The token is stored in `~/.config/lazygitlab/config.json` with `0600` file permissions. It can also be provided via the `GITLAB_API_TOKEN` environment variable or the `--gitlab-api-token` CLI flag.

The required token scope is `read_api`.

## Rationale

**Simplicity:**
PAT authentication requires no browser redirect, no OAuth dance, and no token refresh. The user generates a token once in the GitLab UI and provides it to the tool.

**Universal support:**
Personal Access Tokens work against both GitLab.com and all versions of self-hosted GitLab, including air-gapped instances.

**Scope control:**
The `read_api` scope grants read-only access to the API. Requesting minimum scope is consistent with the principle of least privilege and aligns with the tool's read-only MR and pipeline viewing purpose.

**No browser dependency:**
OAuth 2.0 would require launching a browser for the authorization code flow or implementing a local HTTP callback server. Both are unnecessary complexity for a CLI tool.

## Alternatives Considered

| Alternative | Reason not chosen |
|-------------|------------------|
| **OAuth 2.0** | Requires browser redirect and local callback server; overkill for CLI use |
| **Deploy tokens** | Project-scoped only; cannot list MRs across projects for the current user |
| **SSH keys** | Not usable for REST API calls |

## Consequences

- Token is stored in plaintext in `config.json` — mitigated by `0600` file permissions
- Token input field uses `EchoPassword` mode in the auth modal (characters masked as `*`)
- The token is never logged, printed to stdout, or included in error messages
- Users must manually revoke and replace the token in `config.json` if it is compromised
