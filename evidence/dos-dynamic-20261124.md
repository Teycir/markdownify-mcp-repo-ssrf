# Dynamic DoS verification — MARKITDOWNIFY-2026-02 (2026-11-24 UTC)

Runtime: server spawned via `bun src/index.ts` (Bun v1.3.9, Node v24.18.0 available).
Driver: `poc/mcp-call.ts` (real stdio JSON-RPC `tools/call`).

## Test 1 — slow-drip endpoint (no timeout) — CONFIRMED

- Endpoint: python HTTP server on 127.0.0.1:18995 streaming ~1.3 MB/s forever.
- URL used: `http://127.0.0.1.nip.io:18995/` — hostname (not IP literal) so it
  passes `validateUrl`; ALSO dynamically confirms the DNS/hostname SSRF-bypass
  variant (fetch connected to loopback through a public-looking name).
- Result: `tools/call webpage-to-markdown` remained pending >60 s; only the
  PoC harness timeout fired (`error: timeout waiting for tools/call`).
  The server has NO fetch timeout — the call hangs for the life of the stream.
- Log: `/tmp/dos-drip.log` (transcript excerpt below).

```
[*] tools/call webpage-to-markdown args={"url":"http://127.0.0.1.nip.io:18995/"}
error: timeout waiting for tools/call   (after 60s, harness-side)
```

## Test 2 — large response fully buffered — CONFIRMED (buffering), RSS inconclusive

- Endpoint: python http.server on 127.0.0.1:18996 serving `big.bin` (200 MiB,
  zeros — generated with `dd`, transferred in ~0.07 s on loopback).
- URL: `http://127.0.0.1.nip.io:18996/big.bin`
- Result: the full 200 MiB body was downloaded and buffered; the call then
  failed inside markitdown with `stdout maxBuffer length exceeded` — proving
  `response.arrayBuffer()` materialized the entire body before conversion.
- RSS sampling of the server process during the call stayed ~165 MB flat;
  the buffer window on loopback is too short to capture, and Bun's fetch may
  account memory differently than Node's. Memory-exhaustive impact is therefore
  argued from code (unbounded `arrayBuffer()`) + the confirmed full buffering,
  not from a measured OOM. An infinite stream (Test 1) makes the buffer grow
  without bound over time regardless.

## Test 3 — IP-literal control — CONFIRMED protected path works as intended

- `http://127.0.0.1:18997/` (slow-drip on IPv4 literal) was REJECTED:
  `Error: Fetching http://127.0.0.1:18997/ is potentially dangerous, aborting.`
  → `validateUrl`/`private-ip` does block literal private IPs on the fetch path
  (the repo-URL path is the one with no check at all).

## Conclusion

- No-timeout hang: dynamically verified (Test 1).
- Unbounded buffering: dynamically verified that the entire body is buffered
  (Test 2); OOM impact is code-evident, runtime measurement inconclusive under Bun.
- DNS/hostname bypass of `validateUrl`: dynamically verified as a side effect
  (Tests 1–2 required a nip.io hostname to reach loopback).
