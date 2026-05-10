# Module Documentation (v03)

This document provides a technical overview of the Python modules that constitute the Hybrid File-First Mnemosyne architecture.

---

## 1. Core Modules (`/core`)

### 1.1 `kuzu_manager.py` (The Topological Brain)
**Purpose**: Manages the embedded Graph Database (KùzuDB). Source of truth for the *Liquid Graph* and the *Attention Model*.

**Node schema**:
| Field | Type | Description |
|---|---|---|
| `name` | STRING (PK) | Normalized key |
| `display_name` | STRING | Original casing |
| `activation` | DOUBLE | Heat [0.0, 1.0] |
| `node_type` | STRING | Node, Goal, Task, Observation |
| `scope` | STRING | Private, Internal, Public |
| `last_interaction` | DOUBLE | Unix timestamp of last direct interaction |
| `last_decay_applied` | DOUBLE | Timestamp of last decay (enables retroactive correction) |
| `interaction_count` | INT64 | Historical interaction count |

**Key methods**:
- `add_node(name, initial_activation, node_type, scope)`: Creates or merges a node with full metadata.
- `add_edge(source, target, type, weight)`: Creates relationships (Wikilinks or semantic).
- `get_active_nodes(threshold, scopes)`: Returns hot nodes, optionally filtered by scope.
- `get_dormant_nodes(scopes, min_interactions, days_node, days_goal_task)`: Returns historically active nodes that have gone quiet.
- `update_interaction(name, boost, update_timestamp)`: Applies a heat boost; optionally updates `last_interaction` and `interaction_count`.
- `update_node_metadata(name, node_type, scope)`: Syncs frontmatter fields without touching activation.
- `apply_decay_per_node(decay_rates)`: Applies type-specific, time-proportional decay retroactively using `last_decay_applied`.

**Schema migration**: On startup, if the Node table exists with an older schema, `_migrate_schema()` adds missing columns automatically without data loss.

### 1.2 `vector_store.py` (The Semantic Gland)
**Purpose**: Manages the embedded Vector Database (ChromaDB). Allows finding knowledge based on meaning rather than keywords.
- **Main Class**: `VectorStore`
- **Key Methods**:
  - `upsert_node(name, text, metadata)`: Indexes the content of a Markdown file.
  - `semantic_search(query, scopes, limit)`: Performs a vector search; returns nodes with original casing preserved.
  - `find_similar_nodes(node_name, similarity_threshold, limit)`: Returns nodes semantically similar to a given node (used by Gardener for edge discovery).

### 1.3 `attention.py` (The High-Level Controller)
**Purpose**: Orchestrates the interaction between user/AI stimuli and the topological graph.

**Key methods**:
- `record_interaction(node_name, interaction_type)`: Applies a boost based on interaction type (`file_edit`, `mcp_query`, `proximity`) and triggers proximity propagation to neighbors.
- `_propagate_proximity(source_node_name)`: Applies a small boost to direct neighbors, weighted by edge weight. Does not update timestamps.
- `stimulate(node_names, interaction_type)`: Convenience wrapper for `record_interaction`.
- `apply_decay()`: Delegates to `kuzu_mgr.apply_decay_per_node()` with configured per-type rates.
- `resurface_dormant(scopes)`: Applies a small boost to dormant nodes (capped at `dormant_ceiling`) to surface them in the briefing.

**Configured boost weights** (in `settings.yaml → attention.boost_weights`):
- `file_edit`: 0.6
- `mcp_query`: 0.2
- `proximity`: 0.05

---

## 2. Intelligence Layer (`/butler`)

### 2.1 `initiative.py` (Initiative Engine)
**Purpose**: Decides when the system should be proactive.
- **Logic**: Scans KùzuDB for hot nodes and looks for cold neighbors that provide important context. Scope-aware: only considers nodes within allowed scopes.
- **Key methods**:
  - `get_proactive_context(scopes)`: Returns a text summary of hot→cold connections for LLM injection.
  - `generate_initiatives(scopes)`: Returns structured initiative dicts for the briefing worker.

### 2.2 `llm.py` (LLM Provider)
**Purpose**: A simple abstraction to interact with local (Ollama) or remote (OpenAI-compatible) LLMs. Modes: `mock`, `ollama`, `openai`, `remote`.

---

## 3. Automation Layer (`/workers`)

### 3.1 `file_watcher.py` (The Ground Truth Sync)
**Purpose**: A watchdog daemon that monitors the `knowledge/` directory.
- On file creation/modification: parses Markdown, extracts YAML frontmatter and `[[Wikilinks]]`, updates KùzuDB and ChromaDB, and records a `file_edit` interaction (boost +0.6, timestamp updated).
- **Cold Boot**: On startup, syncs all existing files *without* applying activation boosts — only metadata (node_type, scope, links) is updated. Heat is preserved from the previous state.
- Accepts an optional `am` (AttentionModel) parameter to delegate interaction recording.

**Frontmatter injection**: if a file has no frontmatter (bare markdown), the watcher writes default frontmatter (`title`, `type`, `scope`, `created_at` from file mtime) on first sync.

**Folder defaults** (`_defaults.yaml`): if the file's parent directory contains a `_defaults.yaml`, its keys are merged into the frontmatter before system defaults. This allows per-project defaults (e.g. `project: Ganaghello`, `scope: Private`) without repeating them in every file.

**Typed relations**: after processing `[[WikiLinks]]`, the watcher reads `relations:` from the frontmatter and calls `kuzu_mgr.add_edge()` for each entry, creating persistent typed edges (`PART_OF`, `MANAGES`, etc.).

**LLM enrichment** (background thread): `WikiSyncHandler` accepts an optional `llm` parameter (a `LLMProvider` instance). After each `_sync_file`, if the file has no `relations:` in frontmatter and body > 150 chars (and is not an Observation), the file is queued for enrichment. A daemon thread calls `llm.extract_entities(body)`, filters the returned relationships to those where `source == this node`, and writes them as `relations:` into the frontmatter. The write triggers a new `on_modified` event, which syncs the new edges to KùzuDB. Cold boot does not enqueue files. Files with `relations:` already present are never re-enriched.

> `workers/llm_worker.py` (the old standalone PluginBase/HTTP worker) is superseded by this mechanism and is no longer launched by `start.sh`.

### 3.2 `briefing_worker.py` (The Assistant Interface)
**Purpose**: A CLI utility that prints the current hot themes and proactive suggestions from the Initiative Engine.

### 3.3 `gardener.py` (The Maintenance Daemon)
**Purpose**: Executes three operations each cycle (default: every hour):
1. **Differential decay**: calls `am.apply_decay()` — per-type, retroactive for downtime.
2. **Dormant resurfacing**: calls `am.resurface_dormant()` — small boost to historically active but now cold nodes.
3. **Semantic edge discovery**: for each hot node, queries ChromaDB for similar nodes (≥ 0.85 similarity) and creates `SEMANTICALLY_RELATED` edges in KùzuDB with weight = similarity score.

---

## 4. Gateway Layer (`/gateway`)

### 4.1 `http_server.py`
**Purpose**: Thin FastAPI bridge. Endpoints:
- `GET /status`: Health check.
- `GET /search?q=`: Semantic search (scope-filtered).
- `GET /nodes/{name}`: Fetch a single node.
- `GET /briefing`: Hot nodes + dormant nodes (scope-aware).
- `GET /briefing/longitudinal`: Dormant analysis grouped by type (Goal, Task, Node).
- `GET /graph/stats`: Node counts for KùzuDB and ChromaDB.
- `POST /observations`, `POST /goals`, `POST /tasks`: Create entities as Markdown files.
- `DELETE /nodes/{name}`: Delete a node file.

### 4.2 `mcp_app.py`
**Purpose**: Primary interface for AI Agents via Model Context Protocol (SSE transport).

**Tools exposed**:
- *Retrieval*: `query_knowledge`, `get_memory_briefing`, `get_system_status`
- *Authoring*: `add_observation`, `create_node`, `create_goal`, `create_task`
- *Editing*: `update_task_status`, `update_knowledge_frontmatter`, `forget_knowledge_node`
- *Project management*: `list_projects`, `create_project`, `update_project`
- *Diagnostics*: `trigger_gardening_cycle`, `inspect_file_raw`, `debug_filesystem`

**Create tools** (`create_node`, `create_goal`, `create_task`) share common parameters:
- `folder`: places the file in `knowledge/<folder>/` and inherits that folder's `_defaults.yaml`
- `relations`: comma-separated `"Target:TYPE"` pairs (e.g. `"MyGoal:PART_OF,Giorgio:MANAGES"`), written to frontmatter and synced to KuzuDB by the File Watcher

**`_parse_relations(relations_str)`**: internal helper that converts the `relations` string to the YAML list format stored in frontmatter.

---

## 5. Scripts

### `scripts/simulate_decay.py`
**Purpose**: Visualizes decay curves for all node types using current `settings.yaml` parameters. Useful for tuning decay rates without running the full system.

```bash
python3 scripts/simulate_decay.py
```

---

## 6. Verification Tools

### `diagnostic.py`
**Purpose**: Health-check script that validates connectivity of File System, KùzuDB, and ChromaDB.
