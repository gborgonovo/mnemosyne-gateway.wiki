# User Guide: Chat Interface

Mnemosyne includes a lightweight **Streamlit chat UI** (`mnemosyne-chat-ui/`) that provides a direct conversational interface with The Butler, backed by your knowledge graph.

## Starting the Chat UI

```bash
cd mnemosyne-chat-ui
pip install -r requirements.txt
streamlit run app.py --server.port 8501 --server.address 0.0.0.0
```

Then open `http://localhost:8501` in your browser.

> The Gateway must be running (`./scripts/start.sh`) before starting the chat UI.

## Features

- **Persistent conversations**: Each session is saved to a local SQLite database (`chats.db`), so you can revisit past dialogues.
- **Memory-aware responses**: The Butler queries your knowledge graph on every message, injecting relevant hot nodes and semantic context before generating a response.
- **Sidebar history**: Previous conversations are listed in the sidebar for quick access.

## Primary Interface: MCP

The chat UI is a convenience tool for direct interaction. The **primary interface** for AI agents is the MCP server exposed at `/sse`. Claude.ai, Claude Desktop, and other MCP-compatible clients connect directly to Mnemosyne without the Streamlit UI.

See [[User_Integrations]] for how to connect Claude.ai and other agents.

---
*Want to use Mnemosyne with external apps? See [[User_Integrations]].*
