# Developer Guide: Gateway FastAPI

Il Gateway è il ponte tra il Connectome e il mondo esterno. Implementa un set di API REST e funge da hub per il protocollo **Mnemosyne-RPC**.

## Funzioni Principali

- **Bridge HTTP**: Espone endpoint per aggiungere osservazioni, ingestire documenti e interrogare il grafo.
- **Privacy Enforcement**: Filtra ogni query al database applicando la logica dei *Knowledge Scopes* (Public, Internal, Private).
- **Event Orchestrator**: Notifica i worker registrati quando avvengono cambiamenti significativi nel grafo (es: `NODE_ENERGIZED`).

## Endpoint Chiave

### Processo Input

`POST /process_input`
Riceve testo grezzo, lo salva in una Observation e risponde immediatamente, delegando l'arricchimento alla Knowledge Queue.

### Ingestione Documenti

`POST /ingest`
Gestisce file di grandi dimensioni tramite *Heuristic Chunking*. Archivia il file fisicamente e lancia il processo di scansione semantica in background.

### Briefing & Search

- `GET /briefing`: Restituisce i temi caldi correnti.
- `GET /search`: Esegue ricerche semantiche e strutturali nel grafo.

---
*Per approfondire il modello dei dati sottostante, vedi [[Dev_Graph_Schema]].*
