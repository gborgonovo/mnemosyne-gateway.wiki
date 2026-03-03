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

You can inject Mnemosyne's memory directly into your Open WebUI chats and allow the AI to learn from the conversation.

1. Go to **Workspace -> Functions**.
2. Create a new function by pasting the content of `integrations/open_webui/mnemosyne_function.py`.
3. Activate the filter for your models.
4. Configure the **Valves** in the function settings:
   - `Mnemosyne Url`: The URL of your Mnemosyne Gateway (default: `http://host.docker.internal:4001`).
   - `Enable Search`: If enabled, every message will be enriched with "hot topics" and specific memories extracted from Mnemosyne.
   - `Enable Learning`: If enabled, the system will save memories when the designated tag is detected.
   - `Memo Tag`: The tag used to trigger memory saving (default: `#memo`).
5. **Usage**:
   - **Context**: The AI automatically receives relevant context from Mnemosyne before answering.
   - **Learning**: If you or the AI type `#memo` (or your custom tag) in the chat, the conversation snippet is automatically sent to Mnemosyne to form a new memory.

## 🛡️ Knowledge Scopes: Privacy-First

Remember that you can differentiate visibility:

- **Public**: Data accessible to all external agents.
- **Private**: Your sensitive data, accessible only via authorized clients or the local Dashboard.

---
*For technical architecture details, see [[Dev_Architecture_Overview]].*
