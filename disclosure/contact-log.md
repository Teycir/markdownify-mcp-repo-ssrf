# Disclosure contact log — mcp-markdownify-server SSRF (MARKITDOWNIFY-2026-01)

Target: zcaceres/markdownify-mcp @ `024f97cea9a94cd842c445eea4503c442c79bd71` (v1.1.0)
Channel: GitHub private vulnerability reporting (no SECURITY.md / public email found upstream)

| # | Contact | Address | Purpose | Status | Date (UTC) | Reference |
|---|---------|---------|---------|--------|------------|-----------|
| 1a | zcaceres (vendor) | hello@zach.dev (ProtonMail from Teycir) | Vendor notice + report + evidence | **sent** | 2026-11-24T22:46:26Z | Message-ID `<w0MpniZiaUTWClsMmBTdUp4CCFbiQrv4lAYtbHfrC-rzt_lr2pahFI2okT9puOXLiu8GMwvDp8F0g0ljrjZkTM3nHTWL-q4qk3lI10lwoHQ=@protonmail.com>`; .eml `disclosure/sent/20261124T224626Z-vendor-security-report.eml` sha256 `ddd710fb3aa2c520…` |
| 1b | zcaceres (vendor) | GitHub private vuln report | Vendor notice + report + evidence | fallback | TBD | paste-ready body advisory/vendor-report.md; web form github.com/zcaceres/markdownify-mcp/security/advisories/new — API 404 |
| 2 | VulnCheck | web form | CVE assignment request | **submitted**; no CVE reserved | 2026-11-28T12:05Z | Case `acd9d6e3-802e-4701-934c-7c54324900e8`; acknowledgement logged for review (`submission/vulncheck/acknowledgement-20261128.md`) |
| 3 | VulnCheck | `disclosure@vulncheck.com` | Status + deadline check on the CVE request | sent | 2026-12-02 | Reply requested by 2026-12-04T12:00:00Z; assignment only, no coordination requested. Reply received 2026-12-02; no reply sent — MITRE CNA-LR submission proceeds 2026-12-04T12:00Z, quoting this reply |
| 4 | Vulners (CNA) | cna@vulners.com | CVE ID request | pending | TBD | Message-ID TBD; `submission/vulners/` |

## Sent package

- Attachment: none — the vendor email was body-only; the report repository is the evidence package
- Repo: <https://github.com/Teycir/markdownify-mcp-repo-ssrf> — public since 2026-11-28, published at VulnCheck submission time

## Vendor expectations

- No published SECURITY.md or acknowledgement window — default 72h coordinated-disclosure window applies
- Vendor email found 2026-11-24: hello@zach.dev (published on zach.dev, maintainer Zach Caceres's site)
- Upstream is responsive to issues/PRs but has a large backlog of open audit findings (#108–#139)

## Watch items

- [ ] Vendor acknowledgement — email sent 2026-11-24T22:46:26Z to hello@zach.dev; 72h deadline **2026-11-27T22:46Z**
- [ ] CVE/GHSA assignment — record here and update `report.md` if assigned
- [x] VulnCheck reply received 2026-12-02 — backlog, will assign when the case reaches the queue, no ETA
- [ ] Fix release — re-verify PoC before any public disclosure
- [ ] Disclosure deadline (72h after vendor contact)
