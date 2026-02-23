# Developer Guide: Graph Schema

Mnemosyne utilizza Neo4j con un approccio di **Grafo Liquido**. Invece di ontologie rigide, utilizziamo pochi tipi fondamentali ("Micro-Types") potenziati da metadati dinamici.

## Micro-Types (Labels)

- `Entity`: Nodi-ancora stabili (Persone, Luoghi, Strumenti).
- `Topic`: Temi semantici effimeri o concettuali.
- `Goal`: Obiettivi strategici (possiedono `deadline` e `priority`).
- `Task`: Azioni operative collegate ai Goal.
- `Document` / `DocumentChunk`: Per la gestione di testi estesi.
- `Observation`: Frammenti di memoria episodica legati al tempo.

## Primitive Relazionali

Tutte le relazioni sono pesate e influenzano la propagazione del calore:

- `LINKED_TO`: Associazione generica.
- `DEPENDS_ON`: Blocchi strutturali o prerequisiti.
- `CONTAINS`: Relazione gerarchica (es: Document -> Chunk).
- `MENTIONED_IN`: Lega un'entità a una Observation o Chunk.

## Schema Esempio (Cypher)

```cypher
// Creazione di un'entità con scope privato
CREATE (e:Entity {name: "Progetto Mnemosyne", scope: "Private", activation_level: 1.0})

// Collegamento a un obiettivo
MATCH (e:Entity {name: "Progetto Mnemosyne"})
CREATE (g:Goal {name: "Lancio Wiki", deadline: "2026-03-01"})
CREATE (e)-[:REQUIRES]->(g)
```

## Graph Logic (Energy Decay)

Ogni nodo possiede una proprietà `activation_level` (0.0 - 1.0). Il sistema esegue periodicamente una query di decadimento:
$A_{t} = A_{t-1} \times (1 - K_{decay})$

---
*Per estendere le funzionalità del sistema, consulta la [[Dev_Plugin_Contract]].*
