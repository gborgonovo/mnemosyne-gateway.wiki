# Developer Guide: Graph Schema

Mnemosyne uses Neo4j with a **Liquid Graph** approach. Instead of rigid ontologies, we use a few fundamental types ("Micro-Types") enhanced by dynamic metadata.

## Micro-Types (Labels)

- **`Topic`**: Universal node for concepts, people, tools, places, and digital resources (unifies the former `Entity` and `Resource` types). [UPDATED]
- **`Project`**: Structural containers for related tasks and topics. [NEW]
- `Goal`: Strategic goals (possess `deadline` and `priority`).
- `Task`: Operational actions. Can exist independently of Goals. [UPDATED]
- `Document` / `DocumentChunk`: For managing extended texts.
- `Observation`: Episodic memory fragments. Its raw text (`content`) is indexed for full-text search. [UPDATED]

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
// Creating a project with private scope
CREATE (p:Project {name: "Project Ganaghello", scope: "Private", description: "Renovation of the farmhouse"})

// Linking a task to the project
CREATE (t:Task {name: "Call the plumber", status: "todo", due_date: "2026-03-20"})
CREATE (t)-[:PART_OF]->(p)
```

## Graph Logic (Energy Decay)

Every node has an `activation_level` property (0.0 - 1.0). The system periodically runs a decay query:
$A_{t} = A_{t-1} \times (1 - K_{decay})$

---
*To extend the system's features, consult the [[Dev_Plugin_Contract]].*
