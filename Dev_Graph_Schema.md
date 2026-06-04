# Developer Guide: Graph Schema (v03)

In Mnemosyne v0.3, the graph schema is managed by **KùzuDB**. The schema is intentionally minimal to allow maximum semantic flexibility.

## Data Structures

### 1. Node Table (`Node`)

Every entry in your `knowledge/` directory maps to a row in this table.

| Property | Type | Description |
|---|---|---|
| `name` | STRING (Primary Key) | Normalized key (lowercase, underscores) |
| `display_name` | STRING | Original casing for display |
| `activation` | DOUBLE | Current thermal heat [0.0, 1.0] |
| `node_type` | STRING | `Node`, `Goal`, `Task`, `Observation`, `Journal`, `Reference` |
| `scope` | STRING | `Private`, `Internal`, `Public` |
| `project` | STRING | Project namespace, inherited from the folder's `_defaults.yaml` (empty if none) |
| `last_interaction` | DOUBLE | Unix timestamp of last direct interaction |
| `last_decay_applied` | DOUBLE | Timestamp of last decay (enables retroactive correction) |
| `interaction_count` | INT64 | Total historical interaction count |

### 2. Relationship Table (`RELATES`)

| Property | Type | Description |
|---|---|---|
| `type` | STRING | Edge type string (see below) |
| `weight` | DOUBLE | Influences heat propagation |

Three categories of edges exist, each with a different source of truth and lifetime:

| Category | Types | Source | Weight | Persistent? |
|---|---|---|---|---|
| **WikiLinks** | `LINKED_TO` | `[[WikiLink]]` syntax in file body | 1.0 | Yes — file is source of truth |
| **Typed relations** | `PART_OF`, `BELONGS_TO`, `REQUIRES`, `MANAGES`, `IS_A`, `RELATED_TO`, … | `relations:` list in frontmatter YAML | 1.0 | Yes — frontmatter is source of truth |
| **Semantic** | `SEMANTICALLY_RELATED` | Gardener (ChromaDB similarity ≥ 0.85) | cosine similarity | No — recomputed each cycle, lost on DB rebuild |

**Typed relations** are the recommended way to express explicit structural relationships (e.g. a Task `PART_OF` a Goal, a Person `MANAGES` a Project). They survive full database rebuilds because the File Watcher reads the `relations:` frontmatter field on every sync and recreates the corresponding KuzuDB edges.

---

## Thermal Logic

Heat (`activation`) is not stored in the Markdown files to avoid constant disk writes. It lives exclusively in KùzuDB.

- **Stimulation**: Interaction events boost activation: `file_edit` (+0.6), `mcp_query` (+0.2), `proximity` (+0.05 × edge weight).
- **Propagation**: Heat flows through `RELATES` edges to neighboring nodes after each direct interaction.
- **Decay**: The Gardener applies differential per-type decay proportional to real elapsed time, using `last_decay_applied` for retroactive correction on restarts. Rates per `node_type` live in `config/settings.yaml` (`attention.decay_rates`); e.g. `Journal` decays with a ~40-day half-life, between a Topic (~11 days) and a Task (~2 months). `Reference` nodes are evergreen and never decay.

See [[Theory_Liquid_Graph]] for a full explanation of the attention model.

---

## Project Namespace

The `project` column makes the folder a **queryable namespace**. The File Watcher reads `project` from the frontmatter — which inherits it from the folder's `_defaults.yaml` — and writes it onto the node on every sync. `get_active_nodes()` and `get_dormant_nodes()` accept an optional `project` filter, which powers the `GET /briefing/{project}` endpoint (see [[Dev_Gateway_FastAPI]]). Project is orthogonal to `scope`: scope controls visibility, project groups related work.

---

## Schema Migration

On startup, `kuzu_manager.py` automatically detects missing columns and applies `ALTER TABLE` migrations. This means upgrading from an older schema preserves all existing data.

---

## Node Name Normalization

Node names are normalized to lowercase with underscores internally (`"My Project"` → `"my_project"`), while the `display_name` field preserves the original casing for API responses.

---
*For details on the modules that implement this schema, see [[Dev_Core_Modules]].*
