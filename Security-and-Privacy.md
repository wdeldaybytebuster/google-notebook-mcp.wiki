# Security Architecture & Threat Model

The **Google Notebook MCP Gateway** is engineered under a strict **Zero-Credential Export** philosophy.

---

## 1. Zero-Credential Export (DBSC / TPM Containment)

### The Threat
Standard web scrapers and unofficial API bridges extract browser session cookies (`SID`, `HSID`, `SSID`) or OAuth bearer tokens (`ya29.*`) and store them in plain-text configuration files or agent transcripts. If an AI agent logs its tool requests, your permanent Google credentials could be leaked to model providers or third-party observability platforms. Furthermore, modern Google accounts utilize **Device Bound Session Credentials (DBSC)**, which bind session tokens to hardware TPM cryptographic keys that cannot leave the browser process.

### The Defense
1. **In-Browser Execution**: All HTTP network requests to `notebook.google.com` are executed **inside Chrome's main network stack** using `fetch()` with credentials mode `include`.
2. **Zero Cookie Extraction**: The Chrome companion extension never inspects, accesses, or serializes cookie jars. Cookies remain inside Chrome's native C++ network process.
3. **Hardware Key Isolation**: DBSC authentication handshakes occur transparently inside Chrome, requiring no key export.
4. **Mandatory Secret Scrubbing**: All IPC frames passing from the browser companion into the native messaging host must pass through `secret_scrubber.py`. Any accidental token patterns matching Google OAuth tokens, bearer authorization headers, or cookie strings are automatically replaced with `[REDACTED_SECRET]`.

---

## 2. Conservative Mutation Journaling

The gateway implements an SQLite Write-Ahead Logging (WAL) Finite State Machine (FSM):
$$\text{PREPARED} \longrightarrow \text{SENT} \longrightarrow \text{CONFIRMED} \mid \text{REJECTED}$$

1. **Deterministic Request Keys**: Every mutation requires a client-supplied `idempotency_key` or `request_key`.
2. **State Freeze on Ambiguity**: If a connection disconnects while in the `SENT` state, the mutation transitions immediately to `UNKNOWN`.
3. **Replay Prohibition**: Automatic replay of `UNKNOWN` records is strictly blocked until active reconciliation proves whether the upstream resource was created.

---

## 3. ADR-011 Interactive Session Locking

1. **Interactive Session Lock**: Operations require selecting a target notebook via `select_notebook`.
2. **Deny-by-Default (Allowlist Enforcement)**: Only notebooks explicitly approved in `~/.config/notebooklm-mcp-bridge/allowlist.json` can be selected.
3. **Single-Notebook Immutability**: Once an MCP session is locked to a notebook, calling `select_notebook` with a different notebook ID returns a `SESSION_LOCKED` error.
