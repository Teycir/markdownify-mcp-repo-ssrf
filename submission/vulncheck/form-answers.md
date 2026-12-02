# VulnCheck submission — mcp-markdownify-server

Form answers used for the VulnCheck web form. One details file per finding (single finding here).

## Form answers

| Field | Value |
|---|---|
| Name to Credit | Teycir |
| Email | teycir@users.noreply.github.com |
| GitHub Username | Teycir |
| On behalf of someone else? | No |
| Vendor name | zcaceres (markdownify-mcp) |
| Product name | mcp-markdownify-server (MCP server, `git-repo-to-markdown` tool) — https://github.com/zcaceres/markdownify-mcp |
| Product URL | https://github.com/zcaceres/markdownify-mcp |
| Tested Version(s) | v1.1.0, commit 024f97cea9a94cd842c445eea4503c442c79bd71 (latest release and HEAD as of 2026-11-24) |
| Vulnerability Details | submission 1 of 2: paste `details-MARKITDOWNIFY-2026-01.md`; submission 2 of 2: paste `details-MARKITDOWNIFY-2026-02.md`. Replace `<REPORT-REPO-URL>` with public repo URL |
| Coordinate disclosure? | No — CVE ID only; the reporter handled vendor notification (vendor has no SECURITY.md; GitHub private reporting only). Corrected 2026-12-02: an earlier draft of this row read "Yes — VulnCheck handles vendor outreach", which is not what was submitted. |
| Already reported to supplier? | Yes — email to hello@zach.dev on 2026-11-24T22:46Z (archived in disclosure/sent/); no acknowledgement after the 72h window. A GitHub private report was drafted but never delivered (API 404) |
| MITRE w/o response? | No |
| Already publicly disclosed? | **Yes** — the report repository was opened to the public at submission time and carries the advisory plus reproduction package; public since 2026-11-28. (Corrected 2026-12-02: this row previously read "No", which contradicted the answer actually submitted.) |
| Generated with AI? | Yes — LLM assistant used for analysis/drafting; reporter executed and verified the PoC live |
| Validated on production code? | Yes — release v1.1.0 code path, live loopback connection reproduced |
| Shodan/Fofa | N/A — self-hosted MCP server, no network fingerprint |
| Plan to publish? | Already published — report repository public since 2026-11-28 |

## Case IDs

| Finding | Case ID | Submitted |
|---|---|---|
| MARKITDOWNIFY-2026-01 | `acd9d6e3-802e-4701-934c-7c54324900e8` | 2026-11-28 12:05 — receipt acknowledged, logged for review |
| MARKITDOWNIFY-2026-02 | see case above — one ID issued for the filing; record separately if VulnCheck opens a second | 2026-11-28 |
