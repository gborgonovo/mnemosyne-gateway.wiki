# Developer Guide: Architecture Overview

Mnemosyne è progettato con un'architettura a **Micro-Kernel Distribuito**. L'obiettivo è mantenere il nucleo del sistema (il grafo) leggero e agnostico rispetto ai modelli linguistici (LLM), delegando l'intelligenza pesante a worker specializzati.

## Componenti Fondamentali

1. **Micro-Kernel (Core)**: Gestisce il database Neo4j e il modello dell'attenzione (calore semantico). È scritto in Python puro e non dipende da LLM.
2. **Gateway (FastAPI)**: Il punto di ingresso centrale. Coordina le richieste HTTP, gestisce gli scope di visibilità e funge da Event Bus.
3. **Distributed Workers**:
   - **LLMWorker**: Si occupa dell'estrazione asincrona di entità e relazioni.
   - **BriefingWorker**: Genera suggerimenti proattivi quando il grafo è "caldo".
   - **Gardener**: Svolge compiti di igiene e manutenzione asincrona.
4. **Knowledge Queue**: Una coda persistente che assicura che nessuna informazione venga persa durante i picchi di carico o i riavvii dei modelli.

## Diagramma di Flusso

```mermaid
graph LR
    User[Utente/Agent] -->|HTTP/MCP| GW[Gateway]
    GW -->|Envia Osservazione| KQ[Knowledge Queue]
    KQ -->|Poll| LW[LLM Worker]
    LW -->|Scrive fatti| CC[Connectome - Neo4j]
    CC -->|Notifica Heat| GW
    GW -->|Iniziativa| User
    GW -.->|Invia Context| User
```

---
*Per i dettagli sul protocollo di comunicazione, vedi [[Dev_Gateway_FastAPI]].*
