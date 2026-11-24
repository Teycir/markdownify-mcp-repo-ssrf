# Vulnerability Details — paste into VulnCheck "Vulnerability Details" (submission 2 of 2)

**Severity:** Medium
**CVSS 3.1:** 6.5 — `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:N/I:N/A:H`
Calculator: https://www.first.org/cvss/calculator/3.1#CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:N/I:N/A:H
**CWE:** CWE-400 (Uncontrolled Resource Consumption)

## Summary

`mcp-markdownify-server` (zcaceres/markdownify-mcp) v1.1.0 URL tools (`webpage-to-markdown`, `youtube-to-markdown`, `bing-search-to-markdown`) fetch caller-supplied URLs via `safeFetch()` with **no timeout** (`fetch` called without `AbortSignal`) and buffer the **entire response body** via `response.arrayBuffer()` with **no size cap** (`src/Markdownify.ts:83-105, 124`). The `maxBuffer` limits in the file apply only to markitdown/repomix child-process stdout, not the HTTP fetch.

## Reproduction

1. Host an endpoint that streams an endless or multi-GB body (or slow-drips bytes).
2. Invoke `webpage-to-markdown` with that URL through any MCP client.
3. The `tools/call` request never returns (no timeout) and/or the Node process heap grows until OOM — each of up to 10 redirect hops repeats the pattern.

Dynamic verification (2026-11-24, real `tools/call` over stdio — evidence/dos-dynamic-20261124.md):
- Slow-drip endpoint (~1.3 MB/s): `webpage-to-markdown` call still pending after 60 s — no fetch timeout exists.
- 200 MiB body: fully buffered via `response.arrayBuffer()` (markitdown then hit its own stdout cap) — unbounded buffering confirmed.
- Control: literal `127.0.0.1` URL correctly rejected by `validateUrl`.

Static: `grep` for `signal|timeout|Content-Length` across `src/` finds only `maxBuffer` on `execFileAsync` calls — nothing bounds the fetch.

## Impact

Request-level resource exhaustion demonstrated: indefinite hang and unbounded buffering. Process-wide OOM is plausible (infinite stream ⇒ unbounded growth) but not measured. Triggerable by any URL an agent is induced to convert — the prompt-injection scenario is the primary MCP threat model.

## Suggested fix

Add `AbortSignal.timeout(...)` to the `fetch` call and cap the body size (check `Content-Length`, or stream with a byte counter aborting past ~50 MB to match the markitdown buffer).

## Disclosure timeline (UTC)

- 2026-11-24 — verified by static analysis against upstream HEAD 024f97c (v1.1.0, latest); no upstream issue covers this path (#34 was stdout `maxBuffer`, different)
- <vendor contact date — pending>
- <+72h> — vendor acknowledgement deadline

## Reporting & AI use

Reporter: Teycir. LLM-assisted analysis/drafting; reporter verified against release code. Not previously reported to the supplier. Not previously requested from MITRE. Reproduction package: <REPORT-REPO-URL>.
