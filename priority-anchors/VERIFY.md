# Anchor verification — markdownify-mcp-repo-ssrf

- Captured locally (UTC): 2026-12-02T23:29:51Z
- Source: Wayback raw capture `id_` — <https://web.archive.org/web/20261202202629id_/https://github.com/Teycir/markdownify-mcp-repo-ssrf>
- Archived bytes: `wayback-20261202202629.html` (49137 bytes), sha256 `8783b897739bdb6acec3795a19ada855f19f751afd3482c1bd8ddbcf878e45a4`
- CDX row: `wayback-20261202202629.cdx.json`, sha256 `c4f26f9546bb919e04fa8fc57d5ff69c0eaad217a4fe09c9cae769a463bbfde2`
- Integrity: SHA-1 of the archived bytes, Base32-encoded, equals the CDX `digest`: `4WDEEONVECJMHMKNWJCX2EWSIKJ5DDAG` — **match**
- Capture timestamp was chosen by the Internet Archive (2026-12-02), independent of the reporter.

## Software Heritage

- Full visit 2026-12-02T21:00:19Z — `swh:1:snp:bf362bbe0f3379f58ad31a8d38deea90c4dc50c5`
- <https://archive.softwareheritage.org/swh:1:snp:bf362bbe0f3379f58ad31a8d38deea90c4dc50c5>
- Origin save request: <https://archive.softwareheritage.org/api/1/origin/save/2718652/>

## Reproduce

```sh
curl -sSL https://web.archive.org/web/20261202202629id_/https://github.com/Teycir/markdownify-mcp-repo-ssrf | sha1sum
# expect 4WDEEONVECJMHMKNWJCX2EWSIKJ5DDAG (Base32 of the SHA-1) and the sha256 above
```
