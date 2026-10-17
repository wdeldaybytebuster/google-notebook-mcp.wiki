# Architecture & Decision Records

The **Google Notebook MCP Gateway** is architected as a 5-tier zero-raw-cookie bridge.

---

## 5-Tier System Topology

```
[Tier 1: AI Coding Client (Claude Code / Cursor / Windsurf)]
       │ (stdio JSON-RPC 2.0)
[Tier 2: MCP Facade (`cli.py mcp`)]
       │ (Local Domain Socket: /tmp/notebooklm-mcp-broker.sock, big-endian length framed)
[Tier 2: Broker Daemon (`cli.py serve`)]
       │ (Local Domain Socket: /tmp/notebooklm-mcp-broker.sock)
[Tier 3: Native Messaging Host (`native_host.py`)]
       │ (Chrome stdio framing: @I, chunked <=512 KiB)
[Tier 4: Browser Companion Extension (MV3 Background Service Worker)]
       │ (DOM fetch() with credentials: "include" in MAIN world)
[Tier 5: Google NotebookLM (notebooklm.google.com)]
```

---

## Architectural Decision Records (ADRs) Summary

| ADR | Title | Decision & Guarantee |
| :--- | :--- | :--- |
| **ADR-001** | Manifest V3 Browser Companion | Use in-browser MV3 execution to preserve Google credentials in Chrome native memory. |
| **ADR-002** | Zero Credential Export & Secret Scrubbing | Scrub all IPC payloads; never extract session cookies or tokens. |
| **ADR-003** | Standalone Native Host Bootstrap | Native host runs via system Python without third-party dependencies. |
| **ADR-004** | Conservative Mutation Journaling | SQLite WAL state machine with state freeze on ambiguous timeouts. |
| **ADR-005** | UTF-16 to Unicode Offset Normalization | Convert JavaScript string indices to Unicode character spans for exact citation ranges. |
| **ADR-006** | Strict Citation Grounding Barrier | Reject responses with zero citations as ungrounded (`UNGROUNDED_RESPONSE`). |
| **ADR-007** | Scotty 3-Step Resumable Uploads | Sliced $\le 512\text{ KiB}$ binary uploads with session URL caching and offset resumption. |
| **ADR-008** | Full Jitter Readiness Polling | Exponential backoff with full jitter to poll source indexing readiness. |
| **ADR-009** | Windows Platform Native Framing & Path Bounds | Binary stdio mode (`os.O_BINARY`) and Windows Named Pipe fallback. |
| **ADR-010** | Continuous MV3 Keepalive | 15-second bidirectional PING/PONG keepalive frames to sustain MV3 service workers. |
| **ADR-011** | Interactive Session Locking | Single-notebook session binding to prevent cross-notebook data leakage. |
| **ADR-012** | Pre-Flight Identity Assertion | Verify active account email before dispatching mutating RPC operations. |
| **ADR-013** | Mid-Stream Transport Severance Deltas | Emit explicit `STREAM_SEVERED` error deltas on unexpected connection loss. |
| **ADR-014** | Atomic SQLite WAL Migration | Guaranteed forward-compatible schema migrations guarded by user version pragmas. |
| **ADR-015** | Closed Schema Surface | Strict enforcement of `additionalProperties: false` across all MCP schemas. |
| **ADR-016** | 108-Character Path Ceiling Guard | Automatic Named Pipe routing when Windows paths exceed UNIX socket buffer limits. |
| **ADR-017** | Project-Level Notebook Binding | Working directory persistence in `.notebook_mcp.json` with in-chat confirmation. |
