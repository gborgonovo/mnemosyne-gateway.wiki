# Phase 4-5: Retrieval, IDs, Operativity — Completion Status

**Date:** 2026-06-11 (evening)
**Status:** All features implemented, tested, and deployed to production (VPS).

---

## Summary of Implementations

### Phase 4a: Eval Harness (Baseline)
- **25 queries** across 4 categories (recall, temporal, abstention, edge)
- **Baseline metrics**: recall@1=69.2%, recall@3=76.9%, recall@5=76.9%, temporal@1=25%, abstain=40%
- **Status**: ✅ `evals/eval_set.json` + runner in main

### Phase 4b: B1 Thermal Re-rank
- **Formula**: `score = similarity × (1 + alpha × activation)`
- **Activation source**: KuzuDB node heat values
- **Implementation**: `core/attention.py::thermal_rerank()`
- **Alpha default**: 0.3 (kill-switch: 0 = pure semantic ranking)
- **Applied to**: `/search` endpoint; future extension to MCP `query_knowledge`
- **Status**: ✅ merge `248302b`, production-ready

### Gate 4: Path-based Node IDs
- **Problem solved**: File-based collisions (`a/note.md` and `b/note.md` → single node)
- **Solution**: Path-based IDs with `__` separator (`folder__subfolder__basename`)
- **Example**: `ganaghello__spazi__stalla__stalla`
- **WikiLink resolution**: Contextual — prefers same top-level project folder
- **Cold boot**: Two-pass (build basename index, then sync) to ensure wikilinks fully resolved
- **Client transparency**: Display names preserved, canonical slug returned by API
- **Status**: ✅ merge `248302b`, in production, eval baseline invariant

### Phase 4d: B4 Chunking
- **Chunker**: `HeuristicChunker` — paragraph-aware splitting with 200-char overlap
- **Trigger**: bodies > 4000 chars → split into 2000-char chunks
- **Storage**: Each chunk as separate ChromaDB document with ID `{node_id}__c{i}`
- **Deduplication**: `semantic_search` and `find_similar_nodes` return canonical node_id (never chunk-suffixed)
- **Cleanup**: `delete_node` and upsert remove orphaned chunks
- **Benefit**: Ganaghello.md (33KB) now fully searchable; previously truncated at 4000 chars
- **Status**: ✅ merge `f9ac84e`, production-ready

### Gate 1 Residual: Per-Client Keys
- **Alfred**: `mnm_sk_alfred_*` scopes [Private, Internal, Public]
- **Ganaghello**: `mnm_sk_ganaghello_*` scopes [Private, Internal, Public]
- **API config**: Updated on VPS `.env` and `api_keys.yaml`
- **Master key**: Retained for CLI/MCP usage; opportunistic retirement as other clients migrate
- **Status**: ✅ complete, deployed to VPS

### B6: Scope Policy (Write Enforcement)
- **New helper**: `_assert_write_scope(scope, api_auth)` — 403 if key lacks required scope
- **Applied to**: `POST /observations`, `/goals`, `/tasks`, `/nodes` and `DELETE /nodes/{name}`
- **Delete safeguard**: Reads file frontmatter scope before removal (fail-closed to Private)
- **Read endpoints**: Already gated via `intersect_scopes`
- **Hierarchy decision**: Explicit declaration preferred (match-exact); implicit hierarchy deemed not worth the complexity at this scale
- **Status**: ✅ merge `bcd1531`, production-ready

### B7a: Systemd Service
- **Unit file**: `deploy/mnemosyne.service`
- **Configuration**: Type=simple, RestartSec=30s, loads `.env` via EnvironmentFile
- **Logging**: journald integration (view with `journalctl -u mnemosyne -f`)
- **Gardener thread**: Now runs as daemon thread inside gateway (no separate process)
- **VPS installation**: Copy unit to `/etc/systemd/system/`, reload, enable, start
- **Status**: ✅ merge `e649484`, deployed to VPS

### B7b: Knowledge Git Backup
- **Script**: `deploy/knowledge_backup.sh` — idempotent daily snapshot
- **Timer**: `deploy/mnemosyne-knowledge-backup.timer` — runs at 02:00 daily, Persistent=true
- **Syncthing coexistence**: `.git/` ignored via `KnowledgeBase/.stignore`
- **Scope**: VPS-local (no remote push; Gate 6 open if future centralization needed)
- **Status**: ✅ merge `5f6c9f5`, deployed to VPS

### B7c: /status Telemetry
- **New fields**:
  - `uptime_seconds`: seconds since gateway start
  - `knowledge.files`: markdown file count
  - `knowledge.nodes_kuzu`: node count in KuzuDB
  - `knowledge.edges_kuzu`: edge count in KuzuDB
  - `knowledge.nodes_by_type`: breakdown by node type
  - `knowledge.docs_chroma`: document count in ChromaDB (includes chunks)
  - `workers.enrich_queue_depth`: existing field, now under workers
  - `workers.gardener_last_run`: ISO timestamp of last gardener cycle
  - `workers.gardener_interval_s`: configured interval
- **Implementation**: `kuzu_manager.get_stats()`, `gardener.last_run` timestamp
- **Status**: ✅ merge `f666c22`, production-ready

### CLAUDE.md Documentation Update
- Reflects all of the above
- Updated data flow, key design decisions, components table
- Removed deferred collision fix (resolved with path IDs)
- Added chunking, thermal re-rank, systemd, knowledge backup
- Updated test commands with eval harness
- **Status**: ✅ merge `77a1d8b`

---

## Production Deployment Checklist

✅ **Code in main branch**: All commits pushed
✅ **Unit tests**: Existing tests pass; new tests for chunking, scope enforcement
✅ **Eval baseline**: 25-query harness with metrics
✅ **systemd unit**: Ready to deploy
✅ **knowledge backup**: Ready to deploy
✅ **API keys**: Alfred and Ganaghello provisioned on VPS
✅ **CLAUDE.md**: Fully current

---

## Open Gates (Non-Critical)

| Gate | Decision |
|---|---|
| **B6 hierarchy** | Decided against. Explicit scope declaration is clearer at this scale. |
| **B7b remote** | Backup is VPS-local. If future centralization needed, decide where: GitHub private? Only VPS? |
| **Eval HTTP mode** | Can run `evals/run_eval.py --api https://memory.borgonovo.org --key <key>` to include thermal re-rank in baseline. Optional. |

---

## Performance Notes

- **Chunking impact**: Chunked nodes have higher ChromaDB doc count (e.g., Ganaghello.md → 16 chunks); dedup in `semantic_search` ensures results stay clean
- **Thermal re-rank overhead**: Re-ranking top-k (k~10) is O(k), negligible vs. embedding latency
- **Gardener thread**: Runs every 3600s (default), low impact on gateway responsiveness
- **Knowledge backup**: git add/commit on 283 files takes <1s; no noticeable impact

---

## Integration Notes

- **Ganaghello**: Will auto-adapt to canonical path-based IDs via existing slug-persistence logic
- **Hermes, OpenWebUI, other clients**: No code changes needed; API response schema unchanged
- **Scope enforcement**: Clients with proper API keys unaffected; only over-privilege prevention added

---

## Next Steps (If Desired)

1. **HTTP eval mode**: Measure thermal re-rank impact empirically
2. **Client migration**: Opportunistically migrate remaining clients (Hermes, open_webui) to dedicated keys
3. **B7b remote**: Decide if knowledge repo needs a GitHub remote
4. **Monitor production**: Watch `/status` telemetry for stability
