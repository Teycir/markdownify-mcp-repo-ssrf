# mcp-markdownify-server — SSRF via `git-repo-to-markdown` repo URL (MARKITDOWNIFY-2026-01)

**`git-repo-to-markdown` fetches attacker-controlled Git URLs with no destination validation — loopback, RFC1918, link-local, and DNS-resolved internal hosts are all reachable, unlike the sibling URL tools which do check.**

`mcp-markdownify-server` (zcaceres/markdownify-mcp) v1.1.0 @ `024f97c` exposes a `git-repo-to-markdown` tool that passes the caller-supplied `url` to repomix (`git ls-remote` / `git clone --depth 1`). `validateRepoUrl()` only checks the URL *scheme* — it never applies the `private-ip` check that `validateUrl()` performs for the `webpage-to-markdown`/`youtube-to-markdown`/`bing-search-to-markdown` tools. Any MCP client (or prompt-injected agent) can make the server issue git smart-HTTP requests to arbitrary internal HTTPS services, and against internal Git hosting (Gitea/GitLab/GitHub Enterprise) the cloned repository contents are returned in the tool output.

Verified live: `repomix --remote https://127.0.0.1:<port>/owner/repo` completed a TLS handshake with a loopback listener — and a full `git clone` of an internal-style repo succeeded, returning its file contents (`secrets.env`) in the Markdown output. Non-blind exfiltration confirmed.

## Contents

- [Disclosure timeline](#disclosure-timeline)
- [The bug, simply](#the-bug-simply)
- [Attack path](#attack-path)
- [Potential harm](#potential-harm)
- [Vulnerabilities found](#vulnerabilities-found)
- [Report metadata](#report-metadata)
- [License](#license)

## Disclosure timeline

All times UTC, each row naming the artifact that records it. The report repository was private throughout and made public only once the VulnCheck submission had been filed.

| Date (UTC) | Event | Source |
|---|---|---|
| 2026-11-24 | Finding verified live against v1.1.0, HEAD `024f97c` — repomix `git ls-remote` reached a loopback listener through the tool's own argument path | `submission/vulncheck/timeline.md`, `evidence/poc-run-20261124.txt` |
| 2026-11-24 | Non-blind exfiltration: a bare repo served by `git-http-backend` on `127.0.0.1:18443` was cloned and `secrets.env` came back in the tool output. Negative checks (symlink following, branch-argument injection) clean | `evidence/repomix-exfil-output.md` |
| 2026-11-24 | Second finding added (MARKITDOWNIFY-2026-02, unbounded fetch/DoS) and the package assembled | `submission/vulncheck/timeline.md` |
| 2026-11-24 22:46:26 | Vendor notified by email to `hello@zach.dev` from `teycir@protonmail.com`, covering both findings | [`disclosure/sent/20261124T224626Z-vendor-security-report.eml`](disclosure/sent/20261124T224626Z-vendor-security-report.eml) |
| 2026-11-25 20:37:41 | Upstream hardening commit `f738d89e` (path resolution, temp-file lifecycle, URL extension parsing) — same fix branch | [f738d89e](https://github.com/zcaceres/markdownify-mcp/commit/f738d89e) |
| 2026-11-25 20:42:34 | **Upstream fix (same remediation this report proposed):** `ac832c22` routes `validateRepoUrl` through `validateUrl` (DNS resolution + IANA reserved-range blocklist) and rejects scp-style `git@host:path`. ~22 h after the email, still no vendor reply | [ac832c22](https://github.com/zcaceres/markdownify-mcp/commit/ac832c22) |
| 2026-11-25 20:43:49 | PR #155 opened for the fix (`fix/security` branch); merged 20:58:17Z | [PR #155](https://github.com/zcaceres/markdownify-mcp/pull/155) |
| 2026-11-25 20:58:19 | Upstream issue #112 (URL destination-validation bypass) closed by the merge | [issue #112](https://github.com/zcaceres/markdownify-mcp/issues/112) |
| 2026-11-25 21:13:09 | Release **1.2.0** ships the fix (`decc473a`) — ~49.5 h before our 72-hour deadline | [decc473a](https://github.com/zcaceres/markdownify-mcp/commit/decc473a) |
| 2026-11-25 21:24:37 | Upstream security advisory GHSA-pxwh-pcrm-vrm3 published, covering the `validateUrl` bypasses and the `validateRepoUrl` repo-path gap (its item 3) | [GHSA-pxwh-pcrm-vrm3](https://github.com/zcaceres/markdownify-mcp/security/advisories/GHSA-pxwh-pcrm-vrm3) |
| 2026-11-26 01:37:13 | CVE-2026-137308 published by the VulnCheck CNA, referencing `ee00464d` and v1.2.0; credits earlier reporters, not this report | [CVE-2026-137308](https://www.cve.org/CVERecord?id=CVE-2026-137308) |
| 2026-11-27 22:46 | 72-hour acknowledgement deadline passed. No vendor reply was received; the code fix had shipped on 2026-11-25 and upstream published its own advisory the same day, without crediting this report. *(Corrected 2026-12-02: earlier wording said "no fix", which was wrong.)* | `submission/vulncheck/timeline.md`; upstream commits and GHSA above |
| 2026-11-28 | Report reviewed; this index, the sourced timeline and the email link added | this README |
| 2026-11-28 12:05 | Submitted to VulnCheck; case ID `acd9d6e3-802e-4701-934c-7c54324900e8` | [`submission/vulncheck/acknowledgement-20261128.md`](submission/vulncheck/acknowledgement-20261128.md) |
| 2026-11-28 | VulnCheck acknowledged receipt — "logged for review", investigation pending. No CVE ID assigned | [`submission/vulncheck/acknowledgement-20261128.md`](submission/vulncheck/acknowledgement-20261128.md) |
| 2026-11-28 | Report repository made public — **a manual visibility change by the reporter, made only after the VulnCheck form was submitted**; nothing was published automatically. The repo was private for the whole audit and the vendor correspondence, so none of this pack existed publicly before the submission | GitHub repository visibility; reporter |
| 2026-12-01 21:25:04 | Upstream opens issue #194 for the residual connect-time IP-pinning gap (DNS rebinding TOCTOU), planned for v2.0.0 | [issue #194](https://github.com/zcaceres/markdownify-mcp/issues/194) |
| 2026-12-02 17:58:34 | Independent re-verification of 1.2.0: repo-URL SSRF fixed. **MARKITDOWNIFY-2026-02 (DoS) is not fixed** — no fetch timeout or download byte cap; `arrayBuffer()` retained | [`FIX_STATUS.md`](FIX_STATUS.md), `~/BugBounty/fix-status/20261202/175756/` |

Vendor channels, in order: `hello@zach.dev` (published address, used) and GitHub private vulnerability reporting as a fallback. The vendor email is archived byte-for-byte, so its message ID and content can be checked rather than taken on trust.

## The bug, simply

The server has a tool `git-repo-to-markdown` that takes a URL and clones it.
It checks that the URL *looks like* a git URL — but never checks *where it
points*. The other URL tools in the same server DO check (they reject
private/loopback addresses). The git tool was added later and nobody applied
the same check.

So an attacker can say "clone `https://192.168.1.1/secret-repo`" and the
server will happily do it — from inside your network, where it can reach
things the attacker can't.

## Attack path

```
You (or your AI agent) asks the tool to convert a repo
        │
        ▼
git-repo-to-markdown { url: "https://internal-host/owner/repo" }
        │
        ▼
validateRepoUrl() — checks syntax only, NOT the destination
        │
        ▼
repomix → git ls-remote / git clone --depth 1
        │
        ▼
Internal Git server (Gitea / GitLab / GitHub Enterprise / git-http-backend)
        │
        ▼
Repo contents returned as Markdown in the tool result
```

The most likely real-world trigger is **prompt injection**: an agent reading
a malicious page or document gets instructed to call this tool with an
internal URL. The tool is marked `readOnlyHint: true`, so agents treat it as
safe to call.

## Potential harm

- **Internal source-code theft** — any Git repo reachable from the machine
  running the MCP server can be cloned and read back: private repos,
  infrastructure configs, secrets committed to git.
- **Internal network scanning / SSRF** — git requests hit arbitrary internal
  HTTPS services (admin panels, APIs, cloud metadata endpoints).
- **Credential exposure** — anything in those repos (tokens, keys, configs)
  ends up in the agent's context, where it can be exfiltrated further.
- Anyone running this MCP server on a machine with access to internal
  services is exposed — which is most self-hosted agent setups.

## Vulnerabilities found

| ID | Vulnerability | Severity | CVSS 3.1 | Status |
|---|---|---|---|---|
| **MARKITDOWNIFY-2026-01** | **SSRF in `git-repo-to-markdown`** — no private-IP/DNS validation on repo URL; internal git repos readable via tool output | **High** | 7.4 `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:N/A:N` | **Fixed in 1.2.0** (`ac832c22`, 2026-11-25); verified 2026-12-02. Submitted to VulnCheck 2026-11-28 |
| **MARKITDOWNIFY-2026-02** | **DoS in URL tools** — unbounded `arrayBuffer()` + no fetch timeout → OOM/hang | **Medium** | 6.5 `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:N/I:N/A:H` | **Unfixed in 1.2.0** — `arrayBuffer()` still has no timeout or byte cap (verified 2026-12-02). Submitted to VulnCheck 2026-11-28 |
| — | scp-style `git@host:path` repo URLs bypass scheme check | Medium | — | **Fixed in 1.2.0** — scp-style rejected by `validateRepoUrl` |
| — | `http://` repo URLs accepted by markdownify's own validator (`validateUrl` allows `http:` and `https:`) | Low | — | Unchanged — hardening note |

Details, evidence, and PoCs: [`report.md`](report.md) · PoC: [`poc/`](poc/) · Submission drafts: [`submission/`](submission/) · Evidence: [`evidence/`](evidence/)

## Report metadata

| Field | Value |
|---|---|
| Target | mcp-markdownify-server (zcaceres/markdownify-mcp) @ `024f97cea9a94cd842c445eea4503c442c79bd71` |
| Tested version | 1.1.0 (latest release; HEAD == release commit as of 2026-11-24) |
| Reporter | Teycir (LLM-assisted analysis; exploitation verified live) |
| Disclosure | Vendor emailed 2026-11-24 (no reply recorded) · **upstream fix `ac832c22` + release 1.2.0 on 2026-11-25** · VulnCheck case `acd9d6e3-802e-4701-934c-7c54324900e8` (2026-11-28) · Vulners CNA pending |

## License

This report repository is licensed under the [MIT License](LICENSE).
It documents vulnerabilities in `mcp-markdownify-server`, which is
copyright its respective authors — no license is claimed over the
target software.
