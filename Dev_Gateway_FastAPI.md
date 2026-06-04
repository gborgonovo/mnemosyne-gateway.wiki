# Developer Guide: Gateway & MCP Server

The Gateway in Mnemosyne v0.3 acts as a lightweight bridge. Its primary role is to expose the knowledge graph through two interfaces: a REST API and an MCP SSE server.

## 1. The MCP Server (`gateway/mcp_app.py`)

This is the **primary interface** for AI agents. It follows the Model Context Protocol specification and allows agents to:
- **Search knowledge**: Combines ChromaDB semantic search with KùzuDB thermal re-ranking.
- **Read content**: Reads Markdown files directly from the `knowledge/` folder.
- **Update metadata**: Modifies the YAML frontmatter of existing notes.
- **Add observations, goals, tasks**: Creates new `.md` files on the fly.
- **Trigger maintenance**: Runs gardening cycles on demand.

**MCP tools exposed**: `query_knowledge`, `add_observation`, `get_memory_briefing`, `create_goal`, `create_task`, `update_task_status`, `update_knowledge_frontmatter`, `forget_knowledge_node`, `trigger_gardening_cycle`, `inspect_file_raw`, `debug_filesystem`, `get_system_status`.

**SSE endpoint**: `GET /sse` (transport for MCP clients).

## 2. The HTTP Gateway (`gateway/http_server.py`)

A thin FastAPI application. The File Watcher runs **inside** this process to hold the exclusive KùzuDB writer lock.

### REST Endpoints

| Method | Path | Description |
|---|---|---|
| `GET` | `/status` | Health check |
| `GET` | `/search?q=` | Semantic search (scope-filtered) |
| `GET` | `/nodes/{name}` | Fetch a single node |
| `GET` | `/graph/stats` | Node counts for KùzuDB and ChromaDB |
| `GET` | `/briefing` | Hot nodes + dormant nodes (scope-aware) |
| `GET` | `/briefing/longitudinal` | Dormant analysis grouped by type |
| `POST` | `/nodes` | Upsert a generic node (create or update); preserves existing frontmatter on update |
| `POST` | `/observations` | Create an observation as a Markdown file |
| `POST` | `/goals` | Create a goal as a Markdown file |
| `POST` | `/tasks` | Create a task as a Markdown file |
| `DELETE` | `/nodes/{name}` | Delete a node and its file |

## 3. Privacy & Scopes

Privacy is enforced at the API key level via `config/api_keys.yaml`:

```yaml
"your_api_key":
  - Private
  - Internal
  - Public
```

The Gateway filters all search and briefing results to the scopes allowed by the presented key.

## 4. Architecture Note

KùzuDB is a single-writer embedded database. Running the File Watcher inside the Gateway process (rather than as a separate process) is a deliberate design choice to avoid write lock conflicts. Do not run `workers/file_watcher.py` as a standalone process when the Gateway is active.

---
*Next, see how [[Dev_Core_Modules]] implement the logic behind these interfaces.*
