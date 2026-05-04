# The Liquid Graph (Attention Model)

The heart of Mnemosyne is not linguistic, but topological. At the center of the system is a **graph attention model** that simulates the flow of human thought.

## The Concept of "Heat" (Activation)

Inspired by the *"Attention is All You Need"* paradigm, Mnemosyne elevates attention from the level of individual tokens (words) to the level of concepts (nodes).

### How it works

Heat is not applied uniformly — it depends on the type of interaction:

| Signal | Event | Boost | Updates timestamp |
|---|---|---|---|
| `file_edit` | File modified on disk | +0.6 | Yes |
| `mcp_query` | Node retrieved via MCP or API | +0.2 | Yes |
| `proximity` | Neighbor of an interacted node | +0.05 × edge weight | No |

1. **Stimulation**: When you edit a file or query a topic, the corresponding node heats up with a boost proportional to the interaction type.
2. **Propagation**: Heat moves along relationships (`LINKED_TO`, `SEMANTICALLY_RELATED`, etc.). If the "Project A" node is hot, its linked tasks will also warm up via the proximity signal.
3. **Initiative Thresholds**: When a node exceeds a critical threshold, Mnemosyne understands that the topic has become the center of your attention and can take initiative.

## The Phenomenon of Decay (Lethe)

Nothing stays hot forever. Mnemosyne implements a **Differential Decay Model** where each node type decays at its own rate, proportional to real elapsed time.

### Decay rates and half-lives

| Type | Hourly rate | Half-life |
|---|---|---|
| `Node` (topic) | 0.0025 | ~11 days |
| `Task` | 0.00045 | ~64 days |
| `Goal` | 0.00026 | ~112 days (~4 months) |
| `Observation` | 0.004 | ~7 days |

Decay is **usage-based, not strictly time-based**: a node remains hot as long as you interact with it. The decay reflects how long *since your last interaction*, not how old the node is.

Decay is applied retroactively: the `last_decay_applied` timestamp allows the system to catch up for any downtime when it restarts.

### Dormant nodes

A node becomes **dormant** when it was historically active but has gone quiet:
- `Node` type: activation < 0.2 and inactive for > 27 days
- `Goal` / `Task`: inactive for > 30 days (regardless of remaining heat)
- Requires at least 5 past interactions to qualify (must have been active before)

The Gardener applies a small resurface boost (+0.05 per cycle, capped at 0.25) to dormant nodes, making them visible in the briefing without competing with genuinely active nodes.

## Semantic Edge Discovery

Beyond explicit Wikilinks, the Gardener periodically discovers **implicit semantic relationships**. For each hot node, it queries ChromaDB for semantically similar nodes (cosine similarity ≥ 0.85) and creates `SEMANTICALLY_RELATED` edges in KùzuDB with weight = similarity score. These edges then participate in the normal proximity propagation, allowing heat to flow between related concepts even without explicit user-defined links.

## The Graph as a Living Entity

Unlike a traditional database, a record in Mnemosyne has an **energetic charge**. This transforms the Connectome into a "Liquid Graph" where the shape of your knowledge changes dynamically based on what is relevant to you *specifically at that moment*.

```mermaid
graph TD
    A[File Edit / MCP Query] -->|Stimulates| B(Central Node)
    B -->|Proximity boost × edge weight| C(Linked & Semantic Neighbors)
    C -->|Threshold Activation| D{The Butler}
    D -->|Initiative| E[Briefing / Suggestion]
    B -.->|Differential Decay by type| F[Dormancy]
    F -.->|Resurface boost by Gardener| G[Briefing — Dormant section]
    H[ChromaDB Similarity] -->|SEMANTICALLY_RELATED edges| B
```

---
*Discover how to interact with this graph in the [[User_Dashboard_Guide]].*
