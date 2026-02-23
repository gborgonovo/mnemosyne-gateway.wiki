# Developer Guide: Plugin Contract (Mnemosyne-RPC)

Mnemosyne può essere esteso tramite worker esterni che comunicano tramite il protocollo **Mnemosyne-RPC** su HTTP.

## Ciclo di Vita del Worker

### 1. Registrazione

All'avvio, un worker deve registrarsi presso il Gateway:
`POST /register`

```json
{
  "worker_id": "my_enrichment_worker",
  "capabilities": ["entity_extraction", "summarization"],
  "endpoint": "http://localhost:5001/process"
}
```

### 2. Pubblicazione Eventi (Pub/Sub)

Il Gateway pubblica eventi quando succedono fatti rilevanti nel Connectome. I worker iscritti ricevono un webhook al loro endpoint.

### 3. Enrichment & Feedback

Il worker elabora il dato (es: usa un LLM per estrarre fatti da una Observation) e restituisce il risultato al Gateway:
`POST /enrich`

```json
{
  "source_observation": "id_123",
  "extracted_entities": [{"name": "Neo4j", "type": "Entity"}],
  "confidence": 0.95
}
```

## Best Practices

- **Resilienza**: Il Gateway riproverà a contattare il worker in caso di timeout.
- **Idempotenza**: Assicurati che processare lo stesso evento due volte non crei duplicati nel grafo.
- **Filtri di Scope**: I worker devono rispettare lo scope inviato nel payload dell'evento.

---
[🏠 Home](Home) | [[Dev_Architecture_Overview]]
