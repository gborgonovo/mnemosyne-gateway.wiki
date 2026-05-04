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
