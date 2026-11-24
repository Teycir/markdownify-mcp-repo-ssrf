# markdownify-mcp — git-repo-to-markdown SSRF (candidate, novel)

Target: zcaceres/markdownify-mcp @ HEAD (v1.1.0), cloned 2026-11-24
Date: 2026-11-24 (UTC)

## Root cause
src/utils.ts validateRepoUrl() checks only URL scheme via isValidRemoteValue (repomix).
No private-ip / loopback / link-local / DNS-resolution check — unlike validateUrl()
used by safeFetch() for the url-based tools.

## Chain
CallTool git-repo-to-markdown {url}
 -> server.ts -> Markdownify.fromRepo (src/Markdownify.ts:153)
 -> validateRepoUrl (utils.ts:71) — scheme-only check
 -> repomix --remote <url> -> git ls-remote / git clone --depth 1

## Verification
1. isValidRemoteValue returns true for:
   https://127.0.0.1/owner/repo
   https://169.254.169.254/latest/meta-data/x/y
   https://localhost:3000/gitea/user/repo
   https://10.0.0.5/internal/repo.git
   http://192.168.1.1/owner/repo
   git@github.com:owner/repo.git  (scp-style; also reported in open PR #135)
2. Live PoC: python http.server on 127.0.0.1:18998;
   repoix --remote https://127.0.0.1:18998/owner/repo
   -> TLS ClientHello received by listener (git ls-remote connection).
   repomix/lib/core/git/gitCommand.js execLsRemote -> git ls-remote --heads --tags -- <url>

## Impact
- Blind SSRF to arbitrary internal HTTPS services (git smart-HTTP requests)
- Non-blind: internal git hosting (Gitea/GitLab/GE) -> full repo contents in tool output
- scp-style git@ reaches ssh :22 (known via PR #135, unmerged)

## Differentiation from known issues
- #112: safeFetch/url-tool SSRF (different code path)
- #123/#108: MD_ALLOWED_PATHS bypasses
- PR #135: get() ~ expansion, isWithinDirectory prefix, scp-style repo URL
- None cover missing destination validation on the repo-clone path.

## Suggested fix
Apply the same destination checks as validateUrl (plus DNS resolution) to
validateRepoUrl, or route repoUrl through a shared SSRF guard; block git@ scp
syntax (PR #135) and non-https schemes.
