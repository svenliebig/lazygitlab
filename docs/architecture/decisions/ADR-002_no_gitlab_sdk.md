# ADR-002 — Direct HTTP Instead of a GitLab SDK

| Field | Value |
|-------|-------|
| Status | Accepted |
| Date | 2026-04 |
| Deciders | Project team |

## Context

lazygitlab needs to communicate with the GitLab REST API v4. Multiple Go GitLab SDK libraries exist (e.g., `xanzy/go-gitlab`). The alternative is to make HTTP calls directly using Go's standard `net/http`.

## Decision

Make GitLab API calls directly using `net/http`. Do not introduce a GitLab SDK dependency.

## Rationale

**Minimal API surface:**
The initial feature set requires exactly two GitLab API endpoints:
1. `GET /api/v4/merge_requests` — list open MRs for the current user
2. `GET /api/v4/projects/:id/merge_requests/:mr_iid/pipelines` — get pipeline status for an MR

Two endpoints do not justify the overhead of a full SDK.

**Dependency minimisation:**
A GitLab SDK is a large dependency with its own transitive dependencies, versioning concerns, and update cycle. Adding it for two endpoints increases binary size and maintenance surface without benefit.

**Type control:**
Defining only the JSON response fields that lazygitlab actually uses avoids tying the codebase to the full SDK type hierarchy. This makes the types smaller, the code clearer, and the JSON parsing faster.

**Authentication simplicity:**
GitLab Personal Access Token authentication requires a single HTTP header (`PRIVATE-TOKEN: <token>`). There is no OAuth flow or token refresh needed.

## Alternatives Considered

| Alternative | Reason not chosen |
|-------------|------------------|
| **`xanzy/go-gitlab`** | Large dependency for 2 endpoints; full type coverage of GitLab API not needed |
| **Auto-generated OpenAPI client** | Heavy tooling; generated code is verbose and hard to read for a small surface area |

## Consequences

- `internal/gitlab/client.go` is a thin, purpose-built HTTP client
- Only the JSON fields actually used by the UI are declared as struct fields (`json:"-"` omitempty for the rest)
- Authentication is a single header set in a shared `doRequest` helper
- If additional endpoints are needed, they are added as methods on the same `Client` struct
