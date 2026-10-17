# Quickstart Guide

Get the **Google Notebook MCP Gateway** running in 3 minutes.

---

## Prerequisites

1. **Python 3.11+** installed.
2. **Google Chrome** (v112+ or Chrome Beta) with access to [Google NotebookLM](https://notebooklm.google.com).
3. **AI Coding Client**: Any client supporting Model Context Protocol (MCP) over stdio.

---

## 5-Step Installation

### Step 1: Clone and Install

```bash
git clone https://github.com/wdeldaybytebuster/google-notebook-mcp.git
cd google-notebook-mcp

# Using pip:
pip install -e .

# Or using uv:
uv sync
```

### Step 2: Register Native Messaging Host

Register the native messaging bridge with your Chrome browser:

```bash
gemini-notebook-mcp install
```
*(On Linux/macOS, this registers the manifest in Chrome's `NativeMessagingHosts` directory. On Windows, it creates the required registry key under `HKCU\Software\Google\Chrome\NativeMessagingHosts`)*.

### Step 3: Load Companion Extension in Chrome

1. Open Chrome and navigate to `chrome://extensions`.
2. Toggle **Developer mode** ON (top-right corner).
3. Click **Load unpacked** (top-left).
4. Select the `src/extension/` directory from this repository.
5. Note the generated **Extension ID** (e.g. `abcdefghijklmnop...`). If different from the default, run:
   ```bash
   gemini-notebook-mcp install --extension-id <COPIED_EXTENSION_ID>
   ```

### Step 4: Launch Gateway & Companion Browser

```bash
gemini-notebook-mcp launch
```

This starts the background IPC broker daemon and opens a dedicated browser session with the companion extension loaded.

### Step 5: Authorize Your Notebooks

Run the interactive allowlist wizard to select which notebooks your AI agents can access:

```bash
gemini-notebook-mcp allowlist seed
```

---

## Next Steps
- Connect your AI client using the **[Client Configuration Guide](Client-Configuration)**.
- Explore the **[Tools Reference](Tools-Reference)** to see all available operations.
