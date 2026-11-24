# Disclosure contact log — mcp-markdownify-server SSRF (MARKITDOWNIFY-2026-01)

Target: zcaceres/markdownify-mcp @ `024f97cea9a94cd842c445eea4503c442c79bd71` (v1.1.0)
Channel: GitHub private vulnerability reporting (no SECURITY.md / public email found upstream)

| # | Contact | Address | Purpose | Status | Date (UTC) | Reference |
|---|---------|---------|---------|--------|------------|-----------|
| 1a | zcaceres (vendor) | hello@zach.dev (ProtonMail from Teycir) | Vendor notice + report + evidence (email, avoids GHSA) | pending | TBD | body-only per policy; archive .eml to disclosure/sent/ |
| 1b | zcaceres (vendor) | GitHub private vuln report | Vendor notice + report + evidence | fallback | TBD | paste-ready body advisory/vendor-report.md; web form github.com/zcaceres/markdownify-mcp/security/advisories/new — API 404 |
| 2 | VulnCheck | web form | CVE assignment request | pending | TBD | Case ID TBD; package `submission/vulncheck/` |
| 3 | Vulners (CNA) | cna@vulners.com | CVE ID request | pending | TBD | Message-ID TBD; `submission/vulners/` |

## Sent package

- Attachment: none planned (body-only per policy); evidence zip on request
- Repo: <owner>/<repo> — currently PRIVATE, flips public at submission time

## Vendor expectations

- No published SECURITY.md or acknowledgement window — default 72h coordinated-disclosure window applies
- Vendor email found 2026-11-24: hello@zach.dev (published on zach.dev, maintainer Zach Caceres's site)
- Upstream is responsive to issues/PRs but has a large backlog of open audit findings (#108–#139)

## Watch items

- [ ] Vendor acknowledgement (GitHub advisory reply)
- [ ] CVE/GHSA assignment — record here and update `report.md` if assigned
- [ ] Fix release — re-verify PoC before any public disclosure
- [ ] Disclosure deadline (72h after vendor contact)
