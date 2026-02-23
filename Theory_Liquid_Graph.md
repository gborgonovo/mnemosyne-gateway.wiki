# Il Grafo Liquido (Attention Model)

Il cuore di Mnemosyne non è linguistico, ma topologico. Al centro del sistema c'è un **modello di attenzione su grafo** che simula il flusso del pensiero umano.

## Il Concetto di "Heat" (Attivazione)

Ispirato dal paradigma *"Attention is All You Need"*, Mnemosyne solleva l'attenzione dal livello dei singoli token (parole) al livello dei concetti (nodi).

### Come funziona

1. **Stimolazione**: Quando nomini un argomento (es: *"Mutuo"*) o carichi un documento, il relativo nodo nel Connectome "scalda".
2. **Propagazione**: Il calore si muove lungo le relazioni (`LINKED_TO`, `DEPENDS_ON`, `EVOKES`). Se il nodo "Mutuo" è caldo, il nodo associato "B&B" inizierà a vibrare.
3. **Soglie d'Iniziativa**: Quando un nodo supera una soglia critica, Mnemosyne capisce che quell'argomento è diventato il centro della tua attenzione e può prendere l'iniziativa.

## Il Fenomeno del Decadimento (Lete)

Nulla resta caldo per sempre. Mnemosyne implementa un **Differential Decay Model**:

- **Topic Generali**: Raffreddano velocemente per far spazio a nuovi pensieri.
- **Goals & Tasks**: Raffreddano più lentamente, mantenendo la visione a lungo termine.
- **Persistent Nodes**: Marcati per non raffreddare mai, rappresentando i pilastri della tua identità digitale.

## Il Grafo come Entità Viva

A differenza di un database tradizionale, il record in Mnemosyne ha una **carica energetica**. Questo trasforma il Connectome in un "Grafo Liquido" dove la forma della tua conoscenza cambia dinamicamente in base a ciò che è rilevante per te *nello specifico momento*.

```mermaid
graph TD
    A[Soggetto/Prompt] -->|Stimola| B(Nodo Centrale)
    B -->|Propaga Calore| C(Nodi Correlati)
    C -->|Attivazione Soglia| D{The Butler}
    D -->|Iniziativa| E[Briefing / Suggerimento]
    B -.->|Decadimento Temporale| F[Oblio/Dormancy]
```

---
*Scopri come interagire con questo grafo nella [[User_Dashboard_Guide]].*
