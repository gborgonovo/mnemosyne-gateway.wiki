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
| `node_type` | STRING | `Node`, `Goal`, `Task`, `Observation` |
| `scope` | STRING | `Private`, `Internal`, `Public` |
| `last_interaction` | DOUBLE | Unix timestamp of last direct interaction |
| `last_decay_applied` | DOUBLE | Timestamp of last decay (enables retroactive correction) |
| `interaction_count` | INT64 | Total historical interaction count |

### 2. Relationship Table (`RELATES`)

This table connects nodes based on `[[Wikilinks]]` in the Markdown content, and `SEMANTICALLY_RELATED` edges discovered by the Gardener.

| Property | Type | Description |
|---|---|---|
| `type` | STRING | `LINKED_TO`, `SEMANTICALLY_RELATED`, etc. |
| `weight` | DOUBLE | Influences heat propagation (1.0 for wikilinks, cosine similarity for semantic) |

---

## Thermal Logic

Heat (`activation`) is not stored in the Markdown files to avoid constant disk writes. It lives exclusively in KùzuDB.

- **Stimulation**: Interaction events boost activation: `file_edit` (+0.6), `mcp_query` (+0.2), `proximity` (+0.05 × edge weight).
- **Propagation**: Heat flows through `RELATES` edges to neighboring nodes after each direct interaction.
- **Decay**: The Gardener applies differential per-type decay proportional to real elapsed time, using `last_decay_applied` for retroactive correction on restarts.

See [[Theory_Liquid_Graph]] for a full explanation of the attention model.

---

## Schema Migration

On startup, `kuzu_manager.py` automatically detects missing columns and applies `ALTER TABLE` migrations. This means upgrading from an older schema preserves all existing data.

---

## Node Name Normalization

Node names are normalized to lowercase with underscores internally (`"My Project"` → `"my_project"`), while the `display_name` field preserves the original casing for API responses.

---
*For details on the modules that implement this schema, see [[Dev_Core_Modules]].*
