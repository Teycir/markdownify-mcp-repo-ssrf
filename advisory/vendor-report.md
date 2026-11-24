# Vendor report — paste into GitHub private vulnerability report
# URL: https://github.com/zcaceres/markdownify-mcp/security/advisories/new
# (Private vulnerability reporting is ENABLED on the repo — verified via API 2026-11-24)
# NOTE: API submission returned 404 for our token; use the web form.
# Covers BOTH findings in one report. Select severity "High" (max of the two).

## Title / Summary

SSRF in git-repo-to-markdown (unvalidated repo URL, non-blind internal repo exfil) + unbounded fetch DoS in URL tools — mcp-markdownify-server ≤1.1.0

## Description (paste body)

Two security findings in mcp-markdownify-server v1.1.0 (commit 024f97cea9a94cd842c445eea4503c442c79bd71), both verified live on 2026-11-24.

### Finding 1 — SSRF in `git-repo-to-markdown` (High — CVSS 7.4, CWE-918)

`validateRepoUrl()` (src/utils.ts:71-87) validates the repo URL by scheme and remote syntax only — it performs **no destination validation** (no private-IP, loopback, link-local, or DNS-resolution check). The sibling fetch tools are protected by `validateUrl()` (src/utils.ts:59-69) which applies `private-ip`; the repo-clone path (added via issue #35) never received the same egress control.

**Impact:** an MCP client or prompt-injected agent can supply internal URLs (`https://127.0.0.1/...`, `https://169.254.169.254/...`, internal Git hosting). repomix runs `git ls-remote` / `git clone --depth 1` against them:

- Blind SSRF to arbitrary internal HTTPS services (git smart-HTTP requests)
- **Non-blind exfiltration** against internal Git hosting (Gitea, GitLab, GitHub Enterprise, git-http-backend): cloned repo contents are returned in the tool output

**Verified end-to-end:** a bare repo served via git-http-backend on 127.0.0.1 was cloned through the exact repomix invocation the tool uses; `secrets.env` contents appeared in the Markdown output. Also verified by spawning the real server and invoking `git-repo-to-markdown` over stdio JSON-RPC — the tool returned the internal repo's secret (`isError: false`).

**Suggested fix:** apply the same destination policy as `safeFetch`/`validateUrl` to repo URLs (scheme allowlist + private/loopback/link-local literal check + DNS resolution), reject `git@` scp-style and non-https schemes; prefer a shared `assertPublicDestination()` helper for all egress paths.

### Finding 2 — Unbounded fetch body + missing timeout in URL tools (Medium — CVSS 6.5, CWE-400)

`safeFetch()` (src/Markdownify.ts:83-105) calls `fetch()` with no `AbortSignal`/timeout, and `toMarkdown()` buffers the entire response via `response.arrayBuffer()` (line 124) with no size cap. The `maxBuffer` limits only cover markitdown/repomix child-process stdout. A URL serving an infinite/slow/multi-GB body hangs the `tools/call` request indefinitely or exhausts the Node heap — remote DoS affecting `webpage-to-markdown`, `youtube-to-markdown`, `bing-search-to-markdown`.

**Verified dynamically:** a slow-drip endpoint kept `tools/call` pending >60 s (no timeout), and a 200 MiB body was fully buffered before conversion. **Suggested fix:** `AbortSignal.timeout()` on fetch + maximum body size (Content-Length check or streaming byte counter, ~50 MB to match markitdown buffer).

### Reproduction

Assertion-gated PoCs available: `poc/poc.sh` (validator checks + repomix connection) and `poc/mcp-call.ts` (end-to-end MCP stdio call that asserts the internal secret is returned). Happy to share the full evidence package privately; will publish the report repository upon coordinated disclosure.

### Reporter

Teycir — LLM-assisted analysis/drafting; PoC executed and verified live. Requesting CVE assignment via VulnCheck/Vulners CNA after the 72h coordinated-disclosure window if no response.
