# Disclosure timeline — mcp-markdownify-server (all UTC)

| Date | Event |
|---|---|
| 2026-11-24 | Finding verified live against upstream HEAD `024f97c` (v1.1.0, latest release); PoC run: repomix `git ls-remote` connected to 127.0.0.1 listener through the tool's exact argument path |
| 2026-11-24 | Non-blind PoC: bare repo served via git-http-backend on 127.0.0.1:18443 cloned through repomix; `secrets.env` contents returned in output (`evidence/repomix-exfil-output.md`). Negative checks: symlink-following and branch-arg injection — both clean |
| 2026-11-24 | Report package assembled in this repo (private) |
| 2026-11-24 | Deeper audit pass: second finding MARKITDOWNIFY-2026-02 (unbounded fetch/DoS) added; hardening notes expanded (isUnconvertedHtml bypass, default-allow file reads, validateUrl bypass variants, SDK pin) |
| 2026-11-24 | GitHub private vuln report prepared (advisory/vendor-report.md); API submission 404 — web form submission pending |
| 2026-11-24T22:46:26Z | **Vendor emailed**: hello@zach.dev via ProtonMail (subject "Security report — mcp-markdownify-server ≤1.1.0: SSRF in git-repo-to-markdown + unbounded fetch DoS"); Message-ID `<w0MpniZiaUTWClsMmBTdUp4CCFbiQrv4lAYtbHfrC-rzt_lr2pahFI2okT9puOXLiu8GMwvDp8F0g0ljrjZkTM3nHTWL-q4qk3lI10lwoHQ=@protonmail.com>`; .eml archived `disclosure/sent/20261124T224626Z-vendor-security-report.eml` |
| 2026-11-27T22:46Z | **Vendor acknowledgement deadline (72h)** — if no reply: flip repo public + submit 2× VulnCheck + Vulners CNA |
| 2026-11-27T22:46Z | Deadline passed with no reply recorded — vendor has not acknowledged either finding |
| 2026-11-28T12:05Z | VulnCheck submission filed (form). Report repo publication and the Vulners CNA email remain outstanding |
| 2026-11-28 | VulnCheck case `acd9d6e3-802e-4701-934c-7c54324900e8` issued; receipt acknowledged — **logged for review**, investigation pending (`acknowledgement-20261128.md`) |
| 2026-12-02 | Status/deadline email sent to `disclosure@vulncheck.com`: the case has no CVE reservation and no written status; reply requested by **2026-12-04T12:00:00Z** to confirm/decline/redirect. Assignment only — vendor notification and coordination were handled by the reporter. |
| 2026-12-02 | **VulnCheck replied 2026-12-02** (Josh Bressers, Vulnerability Analyst): substantial backlog; "We will issue IDs for your submissions when we get to them in our queue"; asked that no deadlines be set. No reservation, no ETA, no decline — the case is claimed, no reply will be sent; the MITRE CNA-LR submission proceeds at 2026-12-04T12:00Z with this reply quoted. |
| 2026-12-04T12:00Z | Stated reply deadline — moot: VulnCheck replied on 2026-12-02 |
| TBD | CVE/GHSA assignment — _pending_, VulnCheck queue, no ETA |

## Vendor channels

1. **Email: hello@zach.dev** (published on zach.dev — preferred, avoids GHSA dependency)
2. GitHub private vulnerability reporting: https://github.com/zcaceres/markdownify-mcp/security/advisories/new (fallback; API submission 404 for our token)

## Notes

- Upstream has open, unmerged PR #135 fixing scp-style repo URLs and allowlist issues — related but does NOT cover this finding (no destination validation on repo URLs).
- Upstream issue #112 tracks the fetch-path SSRF (hostname/DNS bypass of `validateUrl`) — open; this finding is the *missing* guard on the sibling path, not a duplicate.
- Public-disclosure clock starts when the report repo is flipped public at submission time.
