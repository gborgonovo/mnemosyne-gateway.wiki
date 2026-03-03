# User Guide: Integrations

Mnemosyne is designed to be a "headless" middleware. This means you can use it as memory for many other AI agents.

## 🤖 OpenClaw Integration

OpenClaw can use Mnemosyne via the **MCP** protocol or the **HTTP Bridge**.

### HTTP Bridge Method (Skill)

1. Copy `integrations/openclaw/` to the OpenClaw skills folder.
2. Ensure the Mnemosyne Gateway is active on port 4001.
3. OpenClaw will use the `add`, `query`, and `briefing` tools to interact with your graph.

### MCP Method (Direct Configuration)

Add Mnemosyne as an MCP server in your client (e.g., Claude Desktop or OpenClaw):

```json
{
  "mcpServers": {
    "mnemosyne": {
      "command": "/path/to/.venv/bin/python3",
      "args": ["/path/to/gateway/mcp_server.py"]
    }
  }
}
```

## 🌐 Open WebUI Integration

You can deeply integrate Mnemosyne's memory into Open WebUI, turning it into the primary long-term memory of your AI assistant. This is achieved via two components: a **Filter** (for continuous learning and transparent context injection) and a **Tool** (for active investigation by the LLM).

### 1. The Mnemosyne Filter

The filter acts silently in the background, injecting context when the user speaks and saving memories after the AI responds.

1. Go to **Workspace -> Functions**.
2. Create a new function by pasting the content of `integrations/open_webui/mnemosyne_function.py`.
3. Activate the filter for your models and configure the **Valves**:
   - `Mnemosyne Url`: The API endpoint (default: `http://host.docker.internal:4001`).
   - `Project Context`: An optional category (e.g., "Ganaghello Project") that will be prepended to all your messages to organize memories within a specific semantic area.
   - `Enable Search` & `Search Context Limit`: Controls how Mnemosyne injects past memories into the current chat (and up to how many characters).
   - `Enable Continuous Learning`: If enabled, the system continuously learns from your conversations without requiring hashtags.
   - `Incognito Command`: Type this command (default: `/incognito`) in the chat to suspend memory recording and retrieval for the duration of the current session.

### 2. The Active Search Tool

While the filter passively injects "hot topics" and related context, the tool allows the AI to autonomously query Mnemosyne when it realizes it needs more specific information from the past.

1. Go to **Workspace -> Tools**.
2. Create a new tool by pasting the content of `integrations/open_webui/mnemosyne_tool.py`.
3. Enable the tool for your LLM models.
4. If a user asks a complex question about past events, the AI can call `search_memory(query, project_context)` to fetch exact details before generating an answer.

## 🛡️ Knowledge Scopes: Privacy-First

Remember that you can differentiate visibility:

- **Public**: Data accessible to all external agents.
- **Private**: Your sensitive data, accessible only via authorized clients or the local Dashboard.

---
*For technical architecture details, see [[Dev_Architecture_Overview]].*
