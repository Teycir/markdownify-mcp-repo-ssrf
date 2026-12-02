# Fix status — verified 2026-12-02T17:58:34Z

**Verdict: FIXED** for the reported class; residual TOCTOU tracked upstream.

- `ac832c22` "fix(security): harden SSRF URL validation, repo URL checks, and branch validation" (PR #155) and `f738d89e` (PR #104), merged 2026-11-25 20:58Z.
- `validateRepoUrl` now rejects non-http(s) and scp-style SSH and calls `validateUrl` (DNS resolve + IANA special-purpose blocklist + hostname block).
- Released in `1.2.0` (2026-11-25). PR #135 closed unmerged.
- Residual: address validated before connect, no IP pinning — upstream issue #194 (open, planned v2.0.0).

Evidence: `$HOME/BugBounty/fix-status/20261202/175756/evidence/markdownify-utils-main.ts`.
