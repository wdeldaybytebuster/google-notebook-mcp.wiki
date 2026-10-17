# Client Configuration Guide

Drop-in configurations to connect your AI coding assistant to the **Google Notebook MCP Gateway** via standard MCP stdio JSON-RPC 2.0.

---

## 1. Claude Code

Run this command directly in your terminal:

```bash
claude mcp add gemini-notebook -- python3 -m mcp_gateway.cli mcp
```

Or add to your project `.mcp.json`:

```json
{
  "mcpServers": {
    "gemini-notebook": {
      "command": "python3",
      "args": ["-m", "mcp_gateway.cli", "mcp"]
    }
  }
}
```

---

## 2. Cursor

Add to your project's `.cursor/mcp.json` or your global Cursor settings:

```json
{
  "mcpServers": {
    "gemini-notebook": {
      "command": "python3",
      "args": ["-m", "mcp_gateway.cli", "mcp"],
      "env": {
        "MCP_BROKER_SOCKET": "/tmp/notebooklm-mcp-broker.sock",
        "UV_THREADPOOL_SIZE": "3"
      }
    }
  }
}
```

---

## 3. Windsurf

Add to `~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "gemini-notebook": {
      "command": "python3",
      "args": ["-m", "mcp_gateway.cli", "mcp"],
      "env": {
        "MCP_BROKER_SOCKET": "/tmp/notebooklm-mcp-broker.sock"
      }
    }
  }
}
```

---

## 4. Cline / Roo Code

Add to `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "gemini-notebook": {
      "command": "python3",
      "args": ["-m", "mcp_gateway.cli", "mcp"],
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

---

## 5. Antigravity IDE / VS Code

Add to `~/.gemini/antigravity-ide/mcp_config.json` or workspace `.gemini/config/mcp_config.json`:

```json
{
  "mcpServers": {
    "gemini-notebook": {
      "command": "python3",
      "args": ["-m", "mcp_gateway.cli", "mcp"],
      "env": {
        "MCP_BROKER_SOCKET": "/tmp/notebooklm-mcp-broker.sock",
        "UV_THREADPOOL_SIZE": "3"
      }
    }
  }
}
```

---

## 6. Windows Environments

On Windows, use Named Pipes for the broker socket:

```json
{
  "mcpServers": {
    "gemini-notebook": {
      "command": "python",
      "args": ["-m", "mcp_gateway.cli", "mcp"],
      "env": {
        "MCP_BROKER_SOCKET": "\\\\.\\pipe\\notebooklm-mcp-broker"
      }
    }
  }
}
```
