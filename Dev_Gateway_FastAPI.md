# Developer Guide: Gateway FastAPI

The Gateway is the bridge between the Connectome and the outside world. It implements a set of REST APIs and serves as the hub for the **Mnemosyne-RPC** protocol.

## Main Functions

- **HTTP Bridge**: Exposes endpoints for adding observations, ingesting documents, and querying the graph.
- **Privacy Enforcement**: Filters every database query by applying the *Knowledge Scopes* logic (Public, Internal, Private).
- **Event Orchestrator**: Notifies registered workers when significant changes occur in the graph (e.g., `NODE_ENERGIZED`).

## Key Endpoints

### Input Process

`POST /process_input`
Receives raw text, saves it as an Observation, and responds immediately, delegating enrichment to the Knowledge Queue.

### Document Ingestion

`POST /ingest`
Handles large files via *Heuristic Chunking*. Archives the file physically and launches the semantic scanning process in the background.

### Briefing & Search

- `GET /briefing`: Returns the current hot topics.
- `GET /search`: Performs semantic and structural searches. Uses a **Resilient Fallback** mechanism: Exact Match -> (Optional Vector Search) -> Neo4j Full-Text (Lucene).

### Universal Node CRUD (REST)

The Gateway allows managing specific nodes without LLM involvement:

- `GET /nodes`: List nodes, filterable by `type`.
- `GET /nodes/{name}`: Get detailed node properties.
- `PUT /nodes/{name}`: Upsert a node (Create or Update).
- `DELETE /nodes/{name}`: Delete a specific node.

---

## Security & Authentication

The Gateway uses an **API Key** mechanism to control access, especially when exposed to external networks.

### Identity-to-Scope Mapping

Authentication is managed via `config/api_keys.yaml`. Each key is tied to specific *Knowledge Scopes*:

```yaml
"service_key_123":
  - Public
  - Internal
```

### The `verify_api_key` Dependency

All sensitive endpoints are protected by a FastAPI dependency that:

1. Validates the `X-API-Key` header.
2. Checks if requested scopes intersect with authorized scopes.
3. Denies access (`403 Forbidden`) if no intersection is found.

If `config/api_keys.yaml` is missing, the gateway enters **Open Mode**, allowing all access for local development ease.

---
*To dive deeper into the underlying data model, see [[Dev_Graph_Schema]].*
