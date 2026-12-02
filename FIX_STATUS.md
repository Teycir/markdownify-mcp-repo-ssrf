# Fix status and timeline — mcp-markdownify-server

Verified 2026-12-02T17:58:34Z against upstream `main` `c41b5e84d7b1b4821fee59d3b88d9d7aade56581` (package version 1.2.0).

## Verdict

| Finding | Status |
|---|---|
| MARKITDOWNIFY-2026-01 — SSRF in `git-repo-to-markdown` | **FIXED** in 1.2.0 |
| MARKITDOWNIFY-2026-02 — unbounded fetch / DoS | **NOT FIXED** in 1.2.0 |
| scp-style `git@host:path` scheme bypass | **FIXED** in 1.2.0 |
| Residual: DNS-rebinding TOCTOU (validate-then-connect) | Open upstream as issue #194, planned v2.0.0 |

## Timeline (UTC)

| Time | Event | Ref |
|---|---|---|
| 2026-11-24 22:46:26 | Report emailed to `hello@zach.dev`, two findings | `disclosure/sent/20261124T224626Z-vendor-security-report.eml` |
| 2026-11-25 20:37:41 | Upstream commit `f738d89e` — path resolution, temp-file lifecycle, URL extension parsing | upstream |
| 2026-11-25 20:42:34 | **Fix commit `ac832c22`** — `validateRepoUrl` now calls `validateUrl` (DNS + IANA reserved-range blocklist) and rejects scp-style SSH; branch validation added | upstream |
| 2026-11-25 20:43:49 | PR #155 opened | upstream |
| 2026-11-25 20:58:17 | PR #155 merged | upstream |
| 2026-11-25 20:58:19 | Issue #112 (URL destination-validation bypass) closed | upstream |
| 2026-11-25 21:13:09 | Release **1.2.0** (`decc473a`) ships the fix | upstream |
| 2026-11-25 21:24:37 | Advisory GHSA-pxwh-pcrm-vrm3 published (item 3 = `validateRepoUrl` repo-path gap) | upstream |
| 2026-11-26 01:37:13 | CVE-2026-137308 published by VulnCheck CNA, refs `ee00464d` + v1.2.0; finding 01 is covered by it, finding 02 is not | upstream |
| 2026-11-27 22:46 | Our 72-hour deadline passed; no vendor reply recorded. Fix had shipped ~22 h after the email | this repo |
| 2026-12-01 21:25:04 | Issue #194 opened for connect-time IP pinning, targeted at v2.0.0 | upstream |
| 2026-12-02 17:58:34 | Independent re-verification: finding 01 fixed; finding 02 still present (`arrayBuffer()` without timeout or byte cap; only subprocess `maxBuffer` added) | this file |

## Code evidence (1.2.0)

- `src/utils.ts:193-217` — `validateRepoUrl`: rejects non-http(s), rejects scp-style shorthand, delegates to `validateUrl`.
- `src/utils.ts:152-160` — `validateUrl`: scheme check; `validateUrlDestination` performs DNS lookup + reserved-range filtering.
- `src/Markdownify.ts:145` — `await response.arrayBuffer()` unchanged; no `AbortSignal.timeout` or download size limit on the fetch path.
- `src/Markdownify.ts:50,212` — `execFile` `maxBuffer` 50 MB / 100 MB caps subprocess stdout only.

## Artifact hashes

- `src/utils.ts` @ `c41b5e84`: see `$HOME/BugBounty/fix-status/20261202/175756/evidence/SHA256SUMS.txt`
- dist comparison not applicable (TypeScript project).
