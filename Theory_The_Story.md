# La Storia di Mnemosyne

Benvenuto nel cuore pulsante di questo progetto. Mnemosyne non è nata in un laboratorio, ma da una lacuna pragmatica incontrata durante la ristrutturazione di una casa in campagna destinata a diventare un B&B.

## 1. Il Sogno e la Lacuna

Il classico "botta e risposta" con i modelli linguistici (LLM) soffre di una forma di **amnesia procedurale**. Ogni sessione è un ricominciare da zero. Mnemosyne nasce per colmare questo vuoto, trasformando l'AI da un tool reattivo a un **partner cognitivo**.

L'obiettivo era creare un sistema capace di:

- **Continuità di pensiero** attraverso le settimane.
- **Memoria storica** delle decisioni prese.
- **Iniziativa proattiva**, offrendo spunti quando "sentiti" come rilevanti dal contesto.

## 2. Mnemosyne vs The Butler

Per realizzare questa visione, il sistema è diviso in due entità:

- **Mnemosyne (Il Cervello Silente)**: L'infrastruttura. Un grafo relazionale (*Connectome*) basato su Neo4j che gestisce il calore semantico e i collegamenti.
- **The Butler (La Voce)**: Il layer relazionale. La personalità che traduce lo stato del grafo in interazioni umane, agendo come server MCP o via Gateway.

## 3. Dall'App al Middleware

Inizialmente concepito come monolite, Mnemosyne si è evoluto in un **Cognitive Middleware Headless**. È un ecosistema distribuito dove:

- Un **Gateway (FastAPI)** coordina il traffico.
- Dei **Workers** asincroni estraggono fatti e generano briefing.
- Una **Knowledge Queue** assicura che il sistema possa "pensare" senza bloccare la conversazione.

---
*Questa narrazione riflette la visione del progetto a Febbraio 2026. Per approfondire la filosofia del nome, consulta la [[Theory_Ghiandola_Semantica]].*
