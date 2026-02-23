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
- `GET /search`: Performs semantic and structural searches in the graph.

---
*To dive deeper into the underlying data model, see [[Dev_Graph_Schema]].*
