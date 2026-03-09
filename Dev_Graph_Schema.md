# Developer Guide: Graph Schema

Mnemosyne uses Neo4j with a **Liquid Graph** approach. Instead of rigid ontologies, we use a few fundamental types ("Micro-Types") enhanced by dynamic metadata.

## Micro-Types (Labels)

- `Entity`: Stable anchor nodes (People, Places, Tools).
- `Topic`: Effeminate or conceptual semantic themes.
- `Goal`: Strategic goals (possess `deadline` and `priority`).
- `Task`: Operational actions linked to Goals.
- `Document` / `DocumentChunk`: For managing extended texts.
- `Observation`: Episodic memory fragments linked to time.

## Relational Primitives

All relationships are weighted and influence heat propagation:

- `LINKED_TO`: Generic association.
- `DEPENDS_ON`: Structural blocks or prerequisites.
- `CONTAINS`: Hierarchical relationship (e.g., Document -> Chunk).
- `MENTIONED_IN`: Links an entity to an Observation or Chunk.
- `PART_OF`: Organizational hierarchy (e.g., Team -> Lab). [NEW]
- `MANAGES`: Ownership and management (e.g., Lab -> Project). [NEW]
- `HAS_MEMBER`: Personnel membership (e.g., Team -> Person). [NEW]
- `REQUIRES`: Functional dependency (e.g., Task -> Resource). [NEW]
- `RELATED_TO`: Conceptual or semantic similarity. [NEW]

## Example Schema (Cypher)

```cypher
// Creating an entity with private scope
CREATE (e:Entity {name: "Mnemosyne Project", scope: "Private", activation_level: 1.0})

// Linking to a goal
MATCH (e:Entity {name: "Mnemosyne Project"})
CREATE (g:Goal {name: "Wiki Launch", deadline: "2026-03-01"})
CREATE (e)-[:REQUIRES]->(g)
```

## Graph Logic (Energy Decay)

Every node has an `activation_level` property (0.0 - 1.0). The system periodically runs a decay query:
$A_{t} = A_{t-1} \times (1 - K_{decay})$

---
*To extend the system's features, consult the [[Dev_Plugin_Contract]].*
