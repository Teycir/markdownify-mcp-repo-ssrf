# Priority record — markdownify-mcp unbounded response read

Citation-ready statement of authorship and first disclosure. Cite this file with the
public repository URL; the CVE assigning body should reference it so credit follows
the research even if the same issue is reported again.

| Field | Value |
|---|---|
| Finding | `src/Markdownify.ts:145` reads the full response with `arrayBuffer()` with no timeout or byte cap |
| Finding ID | MARKITDOWNIFY-2026-02 (MARKITDOWNIFY-2026-01 is the SSRF finding, CVE-2026-137308) |
| Affected | 1.2.0 (`c41b5e84d7b1b4821fee59d3b88d9d7aade56581`) |
| Reporter | Teycir (<https://github.com/Teycir>) |
| Public report | https://github.com/Teycir/markdownify-mcp-repo-ssrf |
| Vendor notified | 2026-11-24T22:46:26Z — zcaceres / Zach Caceres (`hello@zach.dev`) |
| This repository public | 2026-11-28 |
| CVE | none assigned |
| CNA | VulnCheck case `acd9d6e3-802e-4701-934c-7c54324900e8`; submission acknowledged ("logged for review"), no CVE ID reserved |
| CNA status request | 2026-12-02 email to `disclosure@vulncheck.com`, reply deadline 2026-12-04T12:00:00Z |
| Advisory source | `report.md` — sha256 `acc28066710d623f9a2b85dc02ec4e9bc7190f2b4aa34738f985d2aea907d6b9` |

## Basis for priority

- The vendor notice predates every public artifact and is archived as raw `.eml` with its
  Message-ID in `disclosure/contact-log.md` or `cna/`.
- The advisory and reproduction package were public before any CVE record for this finding
  existed; no CVE ID has been reserved or published.
- The commit history of this repository carries the disclosure timeline, and the advisory
  hash above pins the text a CNA can reference.

## Independent timestamps

- Wayback Machine snapshot 2026-12-02T20:26:29Z: <https://web.archive.org/web/20261202202629/https://github.com/Teycir/markdownify-mcp-repo-ssrf>
- Software Heritage full visit 2026-12-02T21:00:19Z: `swh:1:snp:bf362bbe0f3379f58ad31a8d38deea90c4dc50c5` — <https://archive.softwareheritage.org/swh:1:snp:bf362bbe0f3379f58ad31a8d38deea90c4dc50c5>
- Archived Wayback capture committed under `priority-anchors/` (sha256 pinned in `priority-anchors/VERIFY.md`); its SHA-1 Base32 equals the CDX digest `4WDEEONVECJMHMKNWJCX2EWSIKJ5DDAG`.

## Not claimed

- No CVE ID, no GHSA, and no vendor acknowledgement of the finding itself.
- Severity ratings are the reporter's own and are not vendor-confirmed.
