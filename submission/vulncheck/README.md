# VulnCheck submission package — mcp-markdownify-server

Status: **READY — awaiting vendor contact window**

| File | Purpose |
|---|---|
| `form-answers.md` | Paste-ready value for every VulnCheck form field |
| `details-MARKITDOWNIFY-2026-01.md` | Vulnerability Details body (severity/CVSS/CWE at top) |
| `MARKITDOWNIFY-2026-01.cve.json` | CVE 5.1 record DRAFT — placeholders only; do NOT submit as a published record until a real CVE ID is assigned |
| `timeline.md` | UTC disclosure timeline; record case ID here on submit |
| `email-to-disclosure.txt` | Fallback: disclosure@vulncheck.com mail body |
| `SHA256SUMS` | Integrity manifest — regenerate after any edit |

## Send gate (do NOT submit before all true)

- [ ] `date -u` is ≥72h past vendor contact (GitHub private vuln report)
- [ ] Vendor has not acknowledged or fixed (check upstream commits + issue replies)
- [ ] Report repo `Teycir/markdownify-mcp-repo-ssrf` flipped PUBLIC
- [ ] `<REPORT-REPO-URL>` placeholders replaced with the public URL in `details-*.md` and `*.cve.json`
- [ ] `MARKITDOWNIFY-2026-0X.cve.json` files remain DRAFTS (placeholders) — never submitted as published CVE records
- [ ] `sha256sum -c SHA256SUMS` passes
- [ ] VulnCheck case ID recorded in `timeline.md` + `form-answers.md` + README status
