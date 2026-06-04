# User Guide: Integrations

Mnemosyne is designed to be a "headless" middleware. Connect it as the memory layer for any MCP-compatible AI agent.

---

## Claude.ai (Remote MCP)

Add Mnemosyne as a remote MCP server in your Claude.ai settings:

1. Go to **Claude.ai → Settings → Integrations**
2. Add a new MCP server:
   - **URL**: `https://your-server/sse`
   - **Header**: `X-API-Key: your_key_here`

Mnemosyne will appear as a connected tool. Claude can then call `query_knowledge`, `add_observation`, `get_memory_briefing`, and other tools directly.

---

## Claude Desktop (Local MCP)

Add to your Claude Desktop MCP config file:

```json
{
  "mcpServers": {
    "mnemosyne": {
      "url": "http://localhost:4001/sse",
      "headers": { "X-API-Key": "your_key_here" }
    }
  }
}
```

---

## Claude Code (Auto-Memory Hook)

Claude Code can automatically mirror its long-term memory to Mnemosyne via a `PostToolUse` hook. Every memory file Claude Code writes gets synced to `knowledge/Sistema/Claude_Code/` (scope `Private`) through the `POST /nodes` REST endpoint.

**Setup:**

1. Copy `~/.claude/hooks/sync_memory_to_mnemosyne.py` to your machine.
2. Add to `~/.claude/settings.json`:

```json
{
  "env": { "MNEMOSYNE_API_KEY": "your_key" },
  "hooks": {
    "PostToolUse": [{
      "matcher": "Write",
      "hooks": [{ "type": "command", "command": "python3 ~/.claude/hooks/sync_memory_to_mnemosyne.py", "timeout": 10 }]
    }]
  }
}
```

The hook runs silently after every file write, exits 0 on any error, and never blocks Claude. See `integrations/claude_code_hook.md` for full documentation.

---

## Open WebUI Integration

Deeply integrate Mnemosyne into Open WebUI via two components in `integrations/open_webui/`:

### 1. The Mnemosyne Filter (`mnemosyne_function.py`)

The filter acts silently in the background, injecting context when the user speaks and saving memories after the AI responds.

1. Go to **Workspace → Functions**.
2. Create a new function by pasting the content of `integrations/open_webui/mnemosyne_function.py`.
3. Activate the filter for your models and configure the **Valves**:
   - `Mnemosyne Url`: The API endpoint (default: `http://host.docker.internal:4001`).
   - `Enable Search` & `Search Context Limit`: Controls context injection.
   - `Enable Continuous Learning`: If enabled, the system learns from conversations automatically.
   - `Incognito Command`: Type this command (default: `/incognito`) to suspend memory for the current session.

### 2. The Active Search Tool (`mnemosyne_tool.py`)

While the filter passively injects "hot topics" and related context, the tool allows the AI to autonomously query Mnemosyne when it needs specific information from the past.

1. Go to **Workspace → Tools**.
2. Create a new tool by pasting the content of `integrations/open_webui/mnemosyne_tool.py`.
3. Enable the tool for your LLM models.

---

## Knowledge Scopes

All integrations respect privacy scopes configured in `api_keys.yaml`:

| Scope | Visibility |
|---|---|
| `Public` | Accessible to all configured agents |
| `Internal` | Accessible to trusted internal agents |
| `Private` | Accessible only to fully-authorized keys |

---
*For architecture details, see [[Dev_Architecture_Overview]].*
