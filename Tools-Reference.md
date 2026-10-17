# MCP Tools Reference

The gateway exposes nine closed tools via standard Model Context Protocol (MCP) JSON-RPC 2.0 stdio transport.

All schemas strictly enforce `additionalProperties: false` (JSON Schema) and `extra="forbid"` (Pydantic v2). Any unrecognized argument immediately returns an `INVALID_ARGUMENT` error envelope.

---

## Tool Directory

| Tool Name | Operation Type | Key Parameters | Description |
| :--- | :--- | :--- | :--- |
| `select_notebook` | Session Lock | `notebook_id` or `title`, `save_for_project` | Locks session to a single notebook (ADR-011) and updates `.notebook_mcp.json`. |
| `list_notebooks` | Read-only | `page_size`, `cursor` | Lists allowlisted notebooks and returns project binding status. |
| `get_notebook_metadata` | Read-only | `notebook_id` (auto-bound) | Retrieves full notebook metadata, sources count, and timestamps. |
| `list_sources` | Read-only | `notebook_id`, `page_size`, `cursor` | Returns all ingested sources, document types, and readiness states. |
| `query_notebook` | Grounded Q&A | `question`, `request_key`, `source_ids` | Streams grounded answers with normalized Unicode citation offsets. |
| `add_source` | Write Mutation | `source`, `idempotency_key`, `wait_until_ready` | Ingests text, URLs, Google Drive documents, or binary files via Scotty. |
| `create_note` | Write Mutation | `title`, `content`, `idempotency_key` | Creates a new user note within the active notebook. |
| `list_notes` | Read-only | `page_size`, `cursor` | Retrieves user notes with upstream schema anomaly canaries. |
| `delete_note` | Write Mutation | `note_id`, `idempotency_key` | Deletes a user note by its unique identifier. |

---

## Tool Details

### 1. `select_notebook`
Locks the active MCP session to a specific notebook.
```json
{
  "notebook_id": "string (optional; UUID format)",
  "title": "string (optional; human-readable title)",
  "save_for_project": "boolean (default: true)"
}
```

### 2. `list_notebooks`
Returns all allowlisted notebooks and the current project configuration.
```json
{
  "page_size": "integer (optional; default: 20, max: 100)",
  "cursor": "string (optional; pagination token)"
}
```

### 3. `query_notebook`
Queries the notebook knowledge base with strict citation grounding (ADR-006).
```json
{
  "question": "string (required; natural language query)",
  "request_key": "string (required; client-generated correlation ID)",
  "source_ids": ["array of strings (optional; targeted source filtering)"]
}
```

### 4. `add_source`
Ingests new sources (text, URLs, Drive files, or binary uploads).
```json
{
  "idempotency_key": "string (required; unique mutation key)",
  "wait_until_ready": "boolean (default: true)",
  "source": {
    "type": "text | url | youtube | drive | file",
    "content": "string (required for text/url/youtube/drive)",
    "filename": "string (required for file uploads)",
    "file_path": "string (required for local file uploads)"
  }
}
```

### 5. `create_note`, `list_notes`, `delete_note`
Manage user notes within the active notebook with SQLite state tracking and upstream schema drift protection.

---

## Standard Error Envelope Contract

All errors return a deterministic JSON error contract:

```json
{
  "ok": false,
  "error": {
    "code": "ALLOWLIST_DENIED | AUTH_REQUIRED | MUTATION_UNKNOWN | INVALID_ARGUMENT | SESSION_UNLOCKED | SESSION_LOCKED | INTERNAL | NOT_FOUND | STREAM_SEVERED | UPSTREAM_SCHEMA_DRIFT",
    "message": "Human-readable explanation",
    "retryable": false
  },
  "_meta": {
    "traceparent": "00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01",
    "mcp_correlation_id": "client-request-id"
  }
}
```
