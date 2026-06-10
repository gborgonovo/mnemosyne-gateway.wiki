# API Evolution: Phase 1-3 (June 2026)

**Status**: Fully implemented and tested (10/10 tests passing)  
**Scope**: Support for typed relations, upsert semantics, scope coherence, and full graph reconciliation

## Overview

This document summarizes the three-phase evolution of the Mnemosyne REST and MCP APIs to support robust client integrations that manage their own domain entities (Tasks, Goals, Journal notes) while projecting only the semantic layer onto the graph.

The original requirements are in `project_documentation_v04/modifiche-mnemosyne.md`.

## What Changed

### Phase 1: Core Bloccanti (R1, R3, R4, C1) + R2

**REST endpoints** `/goals`, `/tasks`, `/nodes` now:
- Accept a **`relations`** field: `"Target:TYPE,Other:TYPE"` syntax (same as already existed on `/nodes`)
- **Upsert by name**: a second POST with the same `name` updates in place, never creates duplicates; preserves `created_at` and `enriched_at`
- Return the **canonical slug** in the response: `{"status":"success","action":"created|updated","name":..., "type":..., "scope":...}`

**R2**: `goal_name` on `/tasks` is now recorded as a `CONTRIBUTES_TO` relation (not an implicit `LINKED_TO` wikilink).

**C1**: A relation target that has no file yet is created as a stub inheriting the **source node's scope and project** (not defaulting to Public).

Example request:
```json
POST /tasks
{
  "name": "task-child-001",
  "scope": "Private",
  "goal_name": "goal-001",
  "relations": "task-parent:PART_OF,area-001:LOCATED_IN"
}

→ 200 {
  "status": "success",
  "action": "created",
  "name": "task-child-001",
  "type": "Task",
  "scope": "Private"
}
```

### Phase 2: Full Edge Reconciliation

When a markdown file is synced:
1. The File Watcher now builds the **desired set** of file-derived edges (from wikilinks and `relations:` frontmatter).
2. It **removes edges** that are no longer declared (typed relations and `LINKED_TO` wikilinks).
3. It **preserves ephemeral edges** computed by other workers (e.g., `SEMANTICALLY_RELATED` from the Gardener).

This completes R1: relations are now truly "reconciled" on each file sync, not just additively merged.

Example: remove a relation, re-sync → the edge disappears from the graph. Change a relation type → old type is dropped, new one appears.

### Phase 3: Refinements (R6, C2-C4) + Schema Declarations

**R6**: Scope coherence
- New singular **`scope`** field on `/goals`, `/tasks` (preferred).
- Legacy **`scopes`** plural still accepted; only its first entry is used.
- Default is **`Private`** (never silently `Public`).

**Schema declarations** (introsponse via `/openapi.json`):
- `NodeWriteResponse`: schema for POST `/goals`, `/tasks`, `/nodes` responses (C4).
- `BriefingResponse`: schema for `GET /briefing` and `GET /briefing/{project}` (C2: `hot_topics` + `dormant` items).
- Field descriptions document ISO `YYYY-MM-DD` for `deadline` (C3).
- `DELETE /nodes/{name}` documented as working for any node type in any subfolder (C4).

## Files Changed

| File | Changes |
|---|---|
| **gateway/http_server.py** | Helper `_upsert_node_file()` + `_resolve_scope()`. Updated models with `scope`, `relations`. New response models `NodeWriteResponse`, `BriefingResponse`. Endpoints decorated with `response_model`. |
| **gateway/mcp_app.py** | `write_markdown()` preserves `created_at`/`enriched_at` in upsert. `create_task()` uses `CONTRIBUTES_TO`. Relations tagged `source: user`. |
| **workers/file_watcher.py** | Full edge reconciliation: `get_outgoing_edges()` check + `delete_edge()` for stale file-derived edges. Ephemeral edges (e.g., `SEMANTICALLY_RELATED`) are preserved. Stubs inherit source scope/project. |
| **core/kuzu_manager.py** | New methods: `get_outgoing_edges()`, `delete_edge()`. |
| **tests/test_api_upsert.py** | 10 new tests covering all phases. |

## Testing

Run the test suite:
```bash
cd /home/giorgio/Projects/mnemosyne-gateway
python3 -m unittest tests.test_api_upsert -v
```

All tests use isolated temporary Kuzu/ChromaDB instances and do not touch production.

### Test Coverage

**Phase 1** (5 tests):
- `test_goal_relations_and_canonical_name`: R1 + R4
- `test_task_relations_and_goal_name_becomes_contributes_to`: R1 + R2
- `test_upsert_is_idempotent_and_preserves_created_at`: R3
- `test_upsert_preserves_enriched_at`: R3 (LLM enrichment provenance)
- `test_singular_scope_takes_precedence`: R6

**Phase 2** (3 tests):
- `test_removed_relation_edge_is_reconciled`: Reconciliation deletes stale edges.
- `test_changed_relation_type_is_reconciled`: Type changes properly swap edges.
- `test_semantically_related_edge_is_preserved`: Gardener edges survive file sync.

**Phase 3** (2 tests):
- `test_relation_stub_inherits_private_scope`: C1
- `test_default_scope_is_private_not_public`: R6

## Design Principles

### File-First Architecture
- All writes go to markdown frontmatter; KuzuDB and ChromaDB are derived.
- Typed relations in `relations:` survive a full database rebuild.
- LLM enrichment respects `source: user` and never overwrites client relations.

### Ephemeral Edges
- Edges created by other workers (Gardener: `SEMANTICALLY_RELATED`) are protected via `EPHEMERAL_EDGE_TYPES`.
- Future computed edges just need to be added to this set.

### Backward Compatibility
- Legacy `scopes` plural is still accepted; `scope` singular preferred.
- MCP tools (`create_goal`, `create_task`) were updated in parallel with REST endpoints.
- Old clients posting without `relations` continue to work.

## Examples

### Create a nested task with multiple typed relations

```json
POST /tasks
{
  "name": "task-implement-feature-x",
  "description": "Implement the new data pipeline",
  "deadline": "2026-09-30",
  "folder": "mnemosyne-gateway",
  "scope": "Private",
  "goal_name": "goal-refactor-backend",
  "relations": "task-design-spec:PART_OF,area-data:LOCATED_IN,contributor-alice:REQUIRES"
}

→ 200 {
  "status": "success",
  "action": "created",
  "name": "task-implement-feature-x",
  "type": "Task",
  "scope": "Private"
}
```

The markdown file created contains:
```yaml
---
type: Task
status: todo
scope: Private
deadline: 2026-09-30
relations:
  - target: goal-refactor-backend
    type: CONTRIBUTES_TO
    source: user
  - target: task-design-spec
    type: PART_OF
    source: user
  - target: area-data
    type: LOCATED_IN
    source: user
  - target: contributor-alice
    type: REQUIRES
    source: user
created_at: 2026-06-11
---
# task-implement-feature-x

Implement the new data pipeline
```

### Update (upsert) that same task

```json
POST /tasks
{
  "name": "task-implement-feature-x",
  "description": "Implement the new data pipeline (now with caching layer)",
  "scope": "Private",
  "goal_name": "goal-refactor-backend",
  "relations": "task-design-spec:PART_OF,area-data:LOCATED_IN"
}

→ 200 {
  "status": "success",
  "action": "updated",
  "name": "task-implement-feature-x",
  "type": "Task",
  "scope": "Private"
}
```

Result: the existing file is updated in place; `created_at` is preserved; the `contributor-alice:REQUIRES` edge is removed (reconciliation).

### Query a project's briefing

```json
GET /briefing/mnemosyne-gateway?scope=Private

→ 200 {
  "hot_topics": ["task-implement-feature-x", "goal-refactor-backend"],
  "dormant": [
    {
      "name": "old-migration-task",
      "type": "Task",
      "days_inactive": 28
    },
    {
      "name": "journal-2026-05-01-notes",
      "type": "Journal",
      "days_inactive": 41
    }
  ],
  "timestamp": "2026-06-11T00:43:21.123456"
}
```

## Next Steps

1. **Deploy**: Roll out to production (e.g., via CI/CD).
2. **Monitoring**: Watch File Watcher logs during the first full sync of existing files with the new reconciliation logic.
3. **Optional**: Implement stub orphan cleanup in the Gardener (stubs without a file and no edges are silently ignored today).
4. **Validation** (future): Stricter validation of `deadline` format (today it's accepted as-is).

## References

- Original request: `project_documentation_v04/modifiche-mnemosyne.md`
- Implementation doc: `project_documentation_v04/implementazione-modifiche-mnemosyne.md`
- Architecture guide: `CLAUDE.md` (in repo root)
- API Schema: `GET /openapi.json` (live endpoint)
