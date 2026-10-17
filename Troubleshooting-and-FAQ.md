# Troubleshooting & FAQ

Common setup hurdles, platform quirks, and error recovery procedures for the **Google Notebook MCP Gateway**.

---

## 1. "Specified native messaging host not found"

**Remedy:**
1. Verify the manifest file is installed in the location Chrome expects on your platform:
   - **Linux:** `~/.config/google-chrome/NativeMessagingHosts/com.mcp.gemini.broker.json` (or `~/.config/chromium/...`)
   - **macOS:** `~/Library/Application Support/Google/Chrome/NativeMessagingHosts/com.mcp.gemini.broker.json`
   - **Windows:** Registry key at `HKCU\Software\Google\Chrome\NativeMessagingHosts\com.mcp.gemini.broker` pointing to the manifest file path.
2. Re-run automated installation:
   ```bash
   gemini-notebook-mcp install --extension-id <YOUR_CHROME_EXTENSION_ID>
   ```

---

## 2. Chrome Extension ID Mismatch

**Remedy:**
- Open `chrome://extensions`, copy the exact Extension ID (32 lowercase letters), and update your registration:
  ```bash
  gemini-notebook-mcp install --extension-id <COPIED_EXTENSION_ID>
  ```
- Restart Chrome.

---

## 3. ChromeOS / Crostini Linux Garcon Bypass

**Remedy:**
- ChromeOS's Garcon daemon intercepts loopback TCP traffic between Crostini and ChromeOS.
- Set `CHROME_PATH=/usr/bin/google-chrome-beta` (or `/usr/bin/google-chrome`) in your `.env` file to ensure the launcher uses the native Linux binary inside Crostini rather than calling out through the Garcon bridge.

---

## 4. Windows 108-Character Path Ceiling (`UNIX_PATH_MAX`)

**Remedy:**
- Windows `AF_UNIX` domain sockets enforce a strict 108-character ceiling in `sockaddr_un`.
- The gateway automatically falls back to Windows Named Pipes (`\\.\pipe\notebooklm-mcp-broker`) when running on Windows.

---

## 5. Extension Service Worker Inactivity & Tab Discard

**Remedy:**
- Manifest V3 service workers sleep after ~30 seconds of idle time. The gateway implements continuous 15-second bidirectional `PING`/`PONG` keepalive frames to sustain the channel.
- The gateway automatically sets `autoDiscardable: false` on the NotebookLM companion tab to protect against low-RAM memory reclamation.

---

## 6. Broker Socket Permission Denied

**Remedy:**
- The broker daemon creates the domain socket with mode `0600` (readable/writable only by your user).
- Ensure your AI client is running as the same local OS user as the broker daemon.
- To purge a stale socket from an unclean shutdown:
  ```bash
  rm -f /tmp/notebooklm-mcp-broker.sock
  gemini-notebook-mcp serve
  ```
