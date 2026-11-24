# MARKITDOWNIFY-2026-01 — SSRF in `git-repo-to-markdown` via unvalidated repo URL

## Report metadata

| Field | Value |
|---|---|
| Target | mcp-markdownify-server (zcaceres/markdownify-mcp) @ `024f97cea9a94cd842c445eea4503c442c79bd71` (v1.1.0) |
| Engagement dir | `/home/teycir/ResearchAIRedTeam/markdownify-mcp` |
| Generated (UTC) | 2026-11-24 |
| Scope | `git-repo-to-markdown` tool URL handling; comparison with `validateUrl` used by fetch-based tools |
| Status | VERIFIED — blind AND non-blind reproduction live on 2026-11-24 (internal repo contents returned in tool output) |
| Disclosure | Vendor contact pending; VulnCheck pending; Vulners CNA pending |

### Versions manifest (all reproduction runs)

| Component | Version |
|---|---|
| Target package | mcp-markdownify-server 1.1.0 (`package.json`), commit `024f97cea9a94cd842c445eea4503c442c79bd71` |
| MCP serverInfo reported by `initialize` | `"0.1.0"` — hardcoded in `src/server.ts:20`, NOT the package version (clarified per review) |
| repomix | 1.12.0 (resolved from `^1.12.0`) |
| @modelcontextprotocol/sdk | 1.27.1 (pinned in `bun.lock`) |
| Runtime used for PoC | Bun v1.3.9 (`bun src/index.ts`); Node v24.18.0 also present |
| zod | ^4.3.6 |

## 1. Executive Summary

### 1.1 Background

`mcp-markdownify-server` is an MCP (Model Context Protocol) server that converts files, URLs, and Git repositories to Markdown. It is commonly attached to MCP-capable agents (Claude Desktop, Cursor, etc.), where tool arguments may be influenced by untrusted content — documents, web pages, or prompt-injected instructions.

The server exposes URL-fetching tools (`webpage-to-markdown`, `youtube-to-markdown`, `bing-search-to-markdown`) protected by `validateUrl()`, which rejects non-http(s) schemes and private/loopback/link-local IP literals via the `private-ip` package. It also exposes `git-repo-to-markdown`, which clones arbitrary Git repositories through repomix.

### 1.2 Overall Posture

The fetch path received SSRF hardening (CVE-2025-65512 class), but the repository-clone path added later (feature request #35) never received equivalent destination validation. `validateRepoUrl()` checks only that the URL parses as a valid remote value and uses an allowed scheme — it performs no check on *where* the connection goes. This is a systemic gap: the security control exists in the codebase but was not applied to the second network-egress path.

### 1.3 Risk Profile

| ID | Severity | CVSS 3.1 | CWE | Title |
|----|----------|----------|-----|-------|
| MARKITDOWNIFY-2026-01 | High | 7.4 — `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:N/A:N` ([calculator](https://www.first.org/cvss/calculator/3.1#CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:N/A:N)) | CWE-918 | SSRF in `git-repo-to-markdown` — unvalidated repo URL reaches internal network |
| MARKITDOWNIFY-2026-02 | Medium | 6.5 — `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:N/I:N/A:H` ([calculator](https://www.first.org/cvss/calculator/3.1#CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:N/I:N/A:H)) | CWE-400 | Unbounded fetch body + no timeout in URL tools — memory exhaustion / indefinite hang |

Vector rationale: `I:N` (was I:L) — the verified PoC demonstrates read-only clone/fetch; no integrity impact was proven, so it was dropped for defensibility. `S:C` — the SSRF crosses from the MCP server's authority into the internal network's. `UI:R` — requires an agent/client to invoke the tool. `AV:N`/`PR:N` — MCP servers are commonly network-reachable and unauthenticated; score drops to ~5.4 if a deployment requires local authenticated invocation (AV:L). If the tool is auto-invoked without user interaction, `UI:N` yields ~8.7. For -02, `UI:N` yields ~7.5.

### 1.4 Recommendation Summary

1. **P0** — Apply destination validation to repo URLs: reuse `validateUrl()` semantics (scheme allowlist + private-IP literal check + DNS resolution check) inside `validateRepoUrl()`, covering every redirect/remote repomix will contact.
2. **P0** — Reject scp-style `git@host:path` and non-https remotes (complements open upstream PR #135).
3. **P1** — Centralize egress policy: one `assertPublicDestination(url)` helper used by both `safeFetch` and `fromRepo`, so future tools cannot bypass it.
4. **P1** — Document the residual DNS-rebinding gap in `validateUrl` itself (tracked upstream as issue #112); the same fix should cover both paths.

## 2. Scope & Methodology

Static review of all TypeScript sources (`src/*.ts`, ~1,340 LOC) plus the vendored repomix code paths exercised at runtime (`repomix/lib/core/git/*`, `repomix/lib/cli/actions/remoteAction.js`). Dynamic verification used a loopback HTTP listener and the exact repomix CLI arguments `Markdownify.fromRepo` constructs. No destructive actions; the only network traffic generated was to `127.0.0.1`.

## 3. Findings

### MARKITDOWNIFY-2026-01 — SSRF in `git-repo-to-markdown`

**Severity:** High — CVSS 3.1 base score **7.4**
`CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:N/A:N`
([first.org calculator](https://www.first.org/cvss/calculator/3.1#CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:N/A:N))
CWE-918 (Server-Side Request Forgery); secondary CWE-20 (Improper Input Validation).

#### Affected product

- `mcp-markdownify-server` ≤ 1.1.0 — `zcaceres/markdownify-mcp` @ `024f97cea9a94cd842c445eea4503c442c79bd71`
- Precondition: MCP client can invoke the `git-repo-to-markdown` tool (default toolset; `readOnlyHint: true` may lead agents to call it on untrusted input)

#### Summary

`Markdownify.fromRepo()` accepts a caller-controlled `url`, validates it with `validateRepoUrl()`, and invokes `repomix --remote <url>`, which runs `git ls-remote` and `git clone --depth 1` against the URL. `validateRepoUrl()` delegates to repomix's `isValidRemoteValue()` (which only requires the value to parse as a Git remote) plus a scheme check for `://`-containing URLs. **No check is performed on the destination IP or hostname** — unlike `validateUrl()`, which applies `private-ip` to fetch-based tools.

#### Root cause

`src/utils.ts:71-87` (`validateRepoUrl`):

```ts
export function validateRepoUrl(repoUrl: string): void {
  if (!repoUrl || !repoUrl.trim()) { throw ... }
  if (!isValidRemoteValue(repoUrl)) { throw ... }
  if (repoUrl.includes("://")) {
    const parsed = new URL(repoUrl);
    if (!["http:", "https:"].includes(parsed.protocol)) { throw ... }
  }
}
```

Contrast `src/utils.ts:59-69` (`validateUrl`), which additionally calls `is_ip_private(parsed.hostname)`.

`src/Markdownify.ts:153-208` (`fromRepo`) passes `repoUrl` to repomix, which reaches `git` in `repoix/lib/core/git/gitCommand.js` (`execLsRemote`, `execGitShallowClone` → `git clone --depth 1 -- <url>`).

#### Verified (live, 2026-11-24 UTC)

1. `isValidRemoteValue()` returns `true` for all of:
   - `https://127.0.0.1/owner/repo`
   - `https://169.254.169.254/latest/meta-data/x/y`
   - `https://localhost:3000/gitea/user/repo`
   - `https://10.0.0.5/internal/repo.git`
   - `http://192.168.1.1/owner/repo`
   - `git@github.com:owner/repo.git`, `internal-host:owner/repo.git` (scp-style)
2. Loopback listener on `127.0.0.1:18998` received a TLS ClientHello when running the exact repomix invocation used by the tool:
   `repomix --remote https://127.0.0.1:18998/owner/repo --style markdown --stdout --quiet`
   → `git ls-remote --heads --tags -- https://127.0.0.1:18998/owner/repo` (see `evidence/`)
3. **Non-blind exfiltration verified**: a bare repo served over HTTPS via `git-http-backend` on `127.0.0.1:18443` was cloned through the same repomix invocation, and the tool-output-equivalent Markdown contains the repo's `secrets.env` contents (`INTERNAL-SECRET-12345 api_key=sk-live-xyz`). Full output: `evidence/repomix-exfil-output.md`; setup notes: `evidence/git-http-backend-poc.md`.

#### Impact

- **Blind SSRF**: the server issues git smart-HTTP requests (`GET /<owner>/<repo>/info/refs?service=git-upload-pack`) to any internal HTTPS endpoint reachable from the MCP server's network position — internal admin panels, APIs, cloud metadata endpoints (request fires even though git parsing fails).
- **Non-blind data return — VERIFIED**: against internal Git hosting (Gitea, GitLab, GitHub Enterprise, `git-http-backend`), `git clone` succeeds and repomix returns the repository's file contents as Markdown in the tool result — internal source-code exfiltration through a tool annotated `readOnlyHint: true`. Reproduced end-to-end on 2026-11-24 (see evidence).
- **SSH variant**: `git@host:path` scp-style URLs pass `validateRepoUrl` (no `://` substring) and repomix's `validateGitUrl` accepts `git@` — reaching internal SSH :22. (Already reported upstream in open PR #135; noted here for completeness, not claimed as novel.)
- Affected demographic: any deployment where the MCP server runs with network reach to internal services — the common case for self-hosted agents on corporate machines or cloud VMs.

#### Steps to reproduce

**One command (end-to-end, spawns the real MCP server):**

```bash
# prerequisites: clone target @ 024f97c, `bun install`, bun on PATH,
# and an "internal" git repo over https (lab setup: evidence/git-http-backend-poc.md)
./poc/poc.sh /path/to/markdownify-mcp https://127.0.0.1:18443/o/internal.git
# -> Stage A: validators accept internal destinations
# -> Stage B: real server tools/call returns INTERNAL-SECRET-12345 in output
```

Manual equivalent:

```bash
# 1. isValidRemoteValue accepts loopback/private destinations:
node --input-type=module -e "
import { isValidRemoteValue } from 'repomix';
console.log(isValidRemoteValue('https://127.0.0.1/owner/repo')); // true
"

# 2. Full chain via MCP: bun poc/mcp-call.ts <target-clone> <repo-url>
#    invokes git-repo-to-markdown {"url": "https://<internal-host>/<owner>/<repo>"}
#    over stdio JSON-RPC against `bun src/index.ts` — asserts the internal
#    repo's secrets.env contents appear in the tool result.
```

Verified transcript: `evidence/poc-run-20261124.txt` (isError:false, secret returned).

#### Evidence artifacts

| Artifact | Description | SHA-256 |
|---|---|---|
| `evidence/EVIDENCE.md` | Finding write-up + verification transcript | see `evidence/SHA256SUMS` |
| `evidence/isvalidremotevalue.txt` | `isValidRemoteValue` acceptance table | see `evidence/SHA256SUMS` |
| `evidence/server-18998.log` | Loopback listener log showing inbound git TLS ClientHello | see `evidence/SHA256SUMS` |
| `evidence/git-http-backend-poc.md` | Non-blind PoC setup + results (internal repo exfil) | see `evidence/SHA256SUMS` |
| `evidence/repomix-exfil-output.md` | repomix Markdown output containing exfiltrated `secrets.env` | see `evidence/SHA256SUMS` |
| `poc/poc.sh` | One-command repro: validator checks + end-to-end MCP call | see `submission/vulncheck/SHA256SUMS` |
| `poc/mcp-call.ts` | Spawns real server, invokes tool over stdio JSON-RPC, asserts secret in output | see `submission/vulncheck/SHA256SUMS` |
| `evidence/poc-run-20261124.txt` | Full poc.sh run transcript (VULNERABLE, secret returned) | see `evidence/SHA256SUMS` |

#### Recommended fix

Route `repoUrl` through the same destination policy as `safeFetch`: after scheme validation, resolve the hostname and reject private/loopback/link-local/reserved destinations (and re-validate on every repomix contact). Reject `git@` scp-style and non-https schemes outright. Ideally extract a shared `assertPublicDestination()` used by both egress paths.

#### References

- CWE-918: https://cwe.mitre.org/data/definitions/918.html
- OWASP SSRF: https://owasp.org/www-community/attacks/Server_Side_Request_Forgery
- Upstream context: issue #112 (fetch-path SSRF, open), PR #135 (scp-style + allowlist fixes, open/unmerged), issue #35 (feature that introduced `git-repo-to-markdown`)

---

### MARKITDOWNIFY-2026-02 — Unbounded fetch body and missing timeout in URL tools (DoS)

**Severity:** Medium — CVSS 3.1 base score **6.5**
`CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:N/I:N/A:H`
([first.org calculator](https://www.first.org/cvss/calculator/3.1#CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:N/I:N/A:H))
CWE-400 (Uncontrolled Resource Consumption).

#### Affected product

- `mcp-markdownify-server` ≤ 1.1.0 — `zcaceres/markdownify-mcp` @ `024f97cea9a94cd842c445eea4503c442c79bd71`
- Tools affected: `webpage-to-markdown`, `youtube-to-markdown`, `bing-search-to-markdown` (all route through `Markdownify.toMarkdown({url})` → `safeFetch`)

#### Summary

`safeFetch()` (`src/Markdownify.ts:83-105`) calls `fetch(currentUrl, { redirect: "manual" })` with **no `AbortSignal`/timeout**, and `toMarkdown()` then calls `response.arrayBuffer()` (`src/Markdownify.ts:124`) buffering the **entire response body into memory with no size cap**. The only `maxBuffer` limits in the file apply to the *markitdown/repomix child-process stdout* — not to the HTTP fetch itself.

#### Verified (dynamic + static, 2026-11-24)

Dynamic (`evidence/dos-dynamic-20261124.md`, real `tools/call` over stdio):
- Slow-drip endpoint (~1.3 MB/s forever): `webpage-to-markdown` call still pending after 60 s — **no fetch timeout exists**.
- 200 MiB body: fully buffered by `response.arrayBuffer()` (markitdown then hit its own stdout cap) — unbounded buffering confirmed; RSS growth not cleanly captured under Bun, OOM argued from code + infinite-stream case.
- Control: literal `127.0.0.1` URL correctly rejected — the fetch-path guard works for IP literals.

Static: no `signal`, `timeout`, or size check exists anywhere on the fetch path (`grep` confirms: only `maxBuffer` on `execFileAsync` calls). Each of up to 10 redirect hops repeats the pattern.

#### Impact

- Request-level resource exhaustion of the MCP server is demonstrated (indefinite hang; unbounded body buffering). Process-wide memory exhaustion is technically plausible — an infinite stream grows the buffer without bound — but a measured OOM was not performed. Triggerable by any URL the agent is induced to convert, including prompt-injection scenarios.
- No upstream issue covers this: #34 (closed) was `maxBuffer` on markitdown *stdout*, a different path.

#### Steps to reproduce

1. Host `http://<attacker>/big` streaming an endless body (or a multi-GB file).
2. Invoke `webpage-to-markdown` with that URL → process memory grows unboundedly / call never returns.
3. Compare: a slow-drip endpoint hangs the request with no timeout.

#### Recommended fix

Add `AbortSignal.timeout(...)` to the `fetch` call and enforce a maximum body size — e.g. check `Content-Length` and/or stream with a byte counter, aborting past a cap (suggest ≤50 MB to match the markitdown buffer).

#### References

- CWE-400: https://cwe.mitre.org/data/definitions/400.html

## 4. Hardening notes (not submitted)

- **scp-style `git@host:path`** reaches `git clone` over SSH — reported upstream in PR #135 (open). Not claimed here.
- **`http://` repo URLs** are rejected only by repomix's downstream `validateGitUrl`, not by markdownify's own validator — defense-in-depth gap.
- **`validateUrl` itself does not resolve DNS** — hostname-based bypasses (`localhost`, `*.nip.io`, rebinding) remain open upstream as issue #112. Additional bypass vectors confirmed on 2026-11-24, all stemming from `private-ip` returning falsy for non-IP-literal hostnames: trailing-dot `http://127.0.0.1./`, bracketed IPv6 `http://[::1]/` and `http://[::ffff:7f00:1]/`, `http://localhost/`, and any DNS name resolving to a private address.
- **`MD_ALLOWED_PATHS` unset ⇒ zero file-access restriction.** `assertPathAllowed()` returns early when no allowlist is configured, so `pdf/image/audio/docx/xlsx/pptx-to-markdown` and `get-markdown-file` will read *any* path the server process can access (e.g. `/etc/passwd` converts to text). The sandbox is opt-in, not opt-out — risky default for an agent-facing tool.
- **`isUnconvertedHtml()` bypassable** (`src/utils.ts:89-92`): case-sensitive `startsWith("<!DOCTYPE")`/`startsWith("<html")` and anchored at position 0 after `trimStart`. `<HTML>`, `<?xml …>`, or a leading `<!-- -->` comment all bypass it, returning raw unconverted HTML to the agent instead of the intended conversion-failure error.
- **`bun.lock` pins `@modelcontextprotocol/sdk@1.27.1`** — SDK advisories published through Oct 2026 (GHSA-6qxp-vccf-f47h, GHSA-rvq5-wwqv-78pq, GHSA-jm63-cq47-j5jp, etc.) affect HTTP transports/OAuth/tasks; this server uses `StdioServerTransport` only, so not exploitable here — but the pin should be bumped.
- **Temp-file leak on markitdown failure** — upstream issue #136 (open). **Predictable temp names** — CVE-2026-14702 (known). **`inferExtensionFromUrl` ignores query/fragment** — upstream issue #137 (open).

## 5. Disclosure status

| Channel | Status |
|---|---|
| Vendor (zcaceres) | Pending — GitHub private vulnerability report (no SECURITY.md/public email found) |
| VulnCheck | Pending — package ready in `submission/vulncheck/` |
| Vulners CNA | Pending — draft in `submission/vulners/` |
