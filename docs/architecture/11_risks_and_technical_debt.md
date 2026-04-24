# 11. Risks and Technical Debt

## Risks

### R-01 — GitLab API Deprecations

**Description:** The GitLab REST API v4 evolves. Endpoint signatures, query parameters, or response shapes may change in future GitLab versions, especially for self-hosted instances running older GitLab releases.

**Probability:** Low — GitLab has generally maintained v4 stability, but self-hosted version mismatches are possible.

**Impact:** Medium — affected endpoints become non-functional until the tool is updated.

**Mitigation:**
- Error messages include the full HTTP response body (status + error text), making API errors visible
- The small number of API calls (2 endpoints) limits exposure
- Pin to API v4 in all request paths

---

### R-02 — No Automatic Pipeline Refresh

**Description:** Pipeline status is fetched once when a MR is highlighted. If a pipeline transitions from `running` to `success` or `failed` while the user is watching, the display does not update automatically.

**Probability:** High — pipelines change state frequently during active development.

**Impact:** Low — the user sees stale status but can press `r` to reload, or re-navigate to the MR to retrigger a pipeline fetch.

**Mitigation:** Add a periodic auto-refresh (e.g., every 30 seconds) for the currently visible MR's pipeline, implemented as a `tea.Tick` command, in a future iteration.

---

### R-03 — No Token Validation on Save

**Description:** There is no validation of the GitLab URL or Personal Access Token during the auth modal. The user can save invalid credentials, which will result in 401/403 errors on every API call until credentials are corrected.

**Probability:** Medium — typos in URL or token are common.

**Impact:** Medium — the tool is unusable until credentials are fixed, which requires manual config file editing or re-running the auth flow.

**Mitigation:** Add a lightweight test request (e.g., `GET /api/v4/user`) after the user submits credentials, and show an inline error in the modal if it fails.

---

### R-04 — GitLab Rate Limiting

**Description:** The GitLab API enforces rate limits (300 req/min authenticated for GitLab.com; configurable on self-hosted). Rapid navigation and frequent pipeline fetches could approach these limits in busy sessions.

**Probability:** Low — typical usage patterns are well within limits.

**Impact:** Low — API calls fail with 429 errors, which surface as `ErrMsg` in the TUI.

**Mitigation:** Cache pipeline results per MR IID in the root model and only re-fetch on explicit refresh or when the cached result is older than a configurable TTL.

---

### R-05 — Self-hosted GitLab TLS Certificates

**Description:** Self-hosted GitLab instances may use self-signed TLS certificates. Go's default HTTP client rejects these, making the tool unusable against such instances.

**Probability:** Medium — common in enterprise environments.

**Impact:** High for affected users.

**Mitigation:** Add an optional `--skip-tls-verify` CLI flag and corresponding config option that configures `http.Transport.TLSClientConfig.InsecureSkipVerify`. Document the security implications clearly.

---

## Technical Debt

### TD-01 — Pipeline Fetch is Not Debounced

Every cursor movement to a new MR in the list immediately triggers a `GET /api/v4/projects/:id/merge_requests/:mr_iid/pipelines` request. Rapid navigation (e.g., holding `j`) will fire many requests in quick succession.

**Impact:** Wasted network requests; potential rate limit pressure.

**Recommendation:** Debounce the pipeline fetch — trigger it only after the cursor has rested on an MR for at least 100ms.

---

### TD-02 — Project ID Lookup Not Cached

The GitLab MR list response includes the project ID for each MR. Each pipeline fetch uses this ID. If the ID lookup requires a separate API call in the future, results should be cached per project.

**Impact:** Currently zero, as the project ID is available in the MR response.

**Recommendation:** Track as a watch item if the API surface expands.

---

### TD-03 — Status Message Not Auto-cleared

`m.statusMsg` (e.g., "Copied!", "Opened in browser", "Authenticated!") is set but never cleared. It remains visible in the status bar until something overwrites it.

**Impact:** Minor visual noise.

**Recommendation:** Clear `statusMsg` after a short timeout using a `tea.Tick` command, or clear it on the next key press.

---

### TD-04 — Single Page MR List (No Pagination)

`ListOpenMRs` fetches a fixed page of results (default 20, configurable up to 100 via `per_page`). Users with many open MRs across many projects will not see them all.

**Impact:** Incomplete MR list for users with many concurrent open MRs.

**Recommendation:** Add `page` offset support with a "load more" action triggered when the cursor reaches the last item in the list.
