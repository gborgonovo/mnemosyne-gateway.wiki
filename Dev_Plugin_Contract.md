# Developer Guide: Extending Mnemosyne

Mnemosyne's architecture is designed for extension. The current extensibility model works through two mechanisms.

## 1. Direct Module Extension

The simplest way to add behavior is to extend the core Python modules:

- **New interaction signals**: Add a new weight to `attention.boost_weights` in `settings.yaml` and call `am.record_interaction(name, "your_signal")` from your code.
- **Custom Gardener tasks**: Subclass or modify `workers/gardener.py` to add new periodic operations alongside decay, dormant resurfacing, and semantic edge discovery.
- **New MCP tools**: Add tools to `gateway/mcp_app.py` following the existing pattern — each tool gets a name, description, and handler function.

## 2. REST API Integration

Any external process can interact with Mnemosyne via the HTTP API:

```bash
# Query knowledge
curl -H "X-API-Key: your_key" "http://localhost:4001/search?q=your+query"

# Add an observation
curl -X POST -H "X-API-Key: your_key" -H "Content-Type: application/json" \
  -d '{"title": "Note", "content": "Content here"}' \
  http://localhost:4001/observations

# Get the thermal briefing
curl -H "X-API-Key: your_key" http://localhost:4001/briefing
```

See [[Dev_Gateway_FastAPI]] for the full endpoint reference.

## 3. Open WebUI Integration

The `integrations/open_webui/` directory contains a **Filter** and a **Tool** for deep integration with Open WebUI:

- **Filter** (`mnemosyne_function.py`): Silently injects memory context into every chat message and saves new observations after each response.
- **Tool** (`mnemosyne_tool.py`): Allows the LLM to actively query Mnemosyne when it needs specific past information.

See [[User_Integrations]] for setup instructions.

---

> **Future direction**: A formal worker registration protocol (webhook-based event subscription) is planned for Horizon 2 to allow external processes to subscribe to graph events without polling.

---
*For architecture details, see [[Dev_Architecture_Overview]].*
