# Developer Guide: Plugin Contract (Mnemosyne-RPC)

Mnemosyne can be extended through external workers communicating via the **Mnemosyne-RPC** protocol over HTTP.

## Worker Lifecycle

### 1. Registration

Upon startup, a worker must register with the Gateway:
`POST /register`

```json
{
  "worker_id": "my_enrichment_worker",
  "capabilities": ["entity_extraction", "summarization"],
  "endpoint": "http://localhost:5001/process"
}
```

### 2. Event Publishing (Pub/Sub)

The Gateway publishes events when significant facts occur in the Connectome. Subscribed workers receive a webhook at their endpoint.

### 3. Enrichment & Feedback

The worker processes the data (e.g., uses an LLM to extract facts from an Observation) and returns the result to the Gateway:
`POST /enrich`

```json
{
  "source_observation": "id_123",
  "extracted_entities": [{"name": "Neo4j", "type": "Entity"}],
  "confidence": 0.95
}
```

## Best Practices

- **Security**: If the Gateway has authentication enabled, workers must include the `X-API-Key` header in all requests (`/register`, `/enrich`).
- **Resilience**: The Gateway will retry contacting the worker in case of timeout.
- **Idempotency**: Ensure that processing the same event twice does not create duplicates in the graph.
- **Scope Filters**: Workers must respect the scope sent in the event payload.

---
[🏠 Home](Home) | [[Dev_Architecture_Overview]]
