# Pastecove Local MCP Server

Pastecove (`v0.3.0+`, macOS 14+) includes an optional, built-in **local read-only MCP (Model Context Protocol) server** so trusted AI coding assistants and local MCP clients (such as **Codex**, **Claude Code**, **WorkBuddy**, and Cursor) can search your Mac clipboard history, screenshot OCR text, pinned items, and text snippets.

- **Official MCP Page:** [https://pastecove.fuzonga.com/mcp](https://pastecove.fuzonga.com/mcp) ([中文页](https://pastecove.fuzonga.com/zh/mcp))
- **Official Website:** [https://pastecove.fuzonga.com/](https://pastecove.fuzonga.com/)
- **Transport:** Local `stdio` (no network access, no listening TCP port)
- **Permissions:** Strictly **read-only** (7 read-only tools — cannot write, edit, or delete data)
- **Default state:** **Off by default** — enable explicitly in Pastecove Settings; turning it off blocks tool calls immediately.

---

## Quick Setup

1. Install [Pastecove](https://pastecove.fuzonga.com/) (`v0.3.4`, signed with Developer ID and notarized by Apple) into `/Applications/Pastecove.app`.
2. Open **Pastecove → Settings → Clipboard → MCP** and toggle local MCP **On**.
3. Click **Copy setup prompt** and paste it directly into Codex, Claude Code, or your MCP client.

### Manual MCP Client Configuration

```json
{
  "mcpServers": {
    "pastecove": {
      "command": "/Applications/Pastecove.app/Contents/MacOS/pastecove-mcp",
      "args": []
    }
  }
}
```

### Example Prompt

> *"Find the order number, opening time, and entrance from my recent ticket screenshot."*

Pastecove's local MCP server searches on-device OCR text across your saved screenshots and clipboard history without uploading your entire clipboard database.

---

## Privacy & Security Notes

- Runs locally under your macOS user account over `stdio` with no open network port.
- Automatically excludes known password managers, private/concealed copies, verification codes, and user-excluded apps.
- Note: When connected to a cloud LLM client, any text returned by a tool call is sent to that model provider by your MCP client. OCR and sensitive-content filters are best-effort and may occasionally miss edge cases.
