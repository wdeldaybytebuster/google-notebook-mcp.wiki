# Welcome to the Google Notebook MCP Wiki

The **Google Notebook MCP Gateway** is an open-source, zero-credential-export bridge connecting AI coding agents (**Claude Code, Cursor, Windsurf, Cline, Antigravity IDE, Zed**) to private [Google NotebookLM](https://notebooklm.google.com) knowledge bases.

---

## 🚀 Key Advantages

- **Zero Credential Export**: All authentication cookies (`SID`, `HSID`, `SSID`) and hardware TPM keys remain strictly inside Google Chrome's native memory process. Credentials never cross IPC boundaries, are never written to disk, and are never logged to AI prompt transcripts.
- **9 Closed MCP Tools**: Grounded natural-language Q&A with Unicode-normalized citation offsets, source cataloging, note creation/listing/deletion, and file ingestion.
- **Interactive Session Lock (ADR-011)**: Locks your AI agent to a single confirmed notebook per session, protecting against accidental cross-notebook tampering.
- **Project Directory Binding**: Working directories automatically persist their chosen notebook in `.notebook_mcp.json` with an interactive conversational confirmation handshake.
- **Resumable Binary Uploads**: Upload PDFs, Markdown, Word documents, and text files directly into NotebookLM with automatic offset resumption and $\le 512\text{ KiB}$ IPC slicing via Google's Scotty protocol.
- **Cross-Platform**: First-class support for **Linux**, **macOS**, and **Windows** (including Windows Named Pipes and automatic path length bounds).

---

## 🗺️ Wiki Sitemap

| Section | Description |
| :--- | :--- |
| **[Quickstart Guide](Quickstart)** | Get running in 3 minutes on Linux, macOS, or Windows. |
| **[Client Configuration](Client-Configuration)** | Copy-paste configuration blocks for Claude Code, Cursor, Windsurf, Cline, Antigravity IDE, and Zed. |
| **[MCP Tools Reference](Tools-Reference)** | Exhaustive reference for all 9 MCP tools, JSON parameters, and error envelopes. |
| **[Project Notebook Binding](Project-Notebook-Binding)** | How `.notebook_mcp.json` binds local workspaces to NotebookLM knowledge bases. |
| **[Security & Threat Model](Security-and-Privacy)** | Deep dive into DBSC/TPM containment, secret scrubbing, and mutation journaling. |
| **[Troubleshooting & FAQ](Troubleshooting-and-FAQ)** | Diagnosing native messaging host registration, extension IDs, and platform quirks. |
| **[Architecture & ADRs](Architecture-and-ADRs)** | 5-Tier architecture topology and the 17 core Architectural Decision Records. |
