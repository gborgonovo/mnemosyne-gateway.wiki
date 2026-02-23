# User Guide: Dashboard Guide

La Dashboard di Mnemosyne è il pannello di controllo della tua mente estesa. Puoi accedervi avviando Streamlit:

```bash
./.venv/bin/streamlit run interface/app.py
```

## 🕸️ Tab Connectome (Graph Visualizer)

In questa sezione esplori graficamente la tua memoria.

- **Search**: Inserisci un nodo (es: "Progetto Casa") per centrare il grafo. Vedrai le connessioni semantiche e la forza dei legami.
- **Dynamics**: I nodi più "caldi" (attivi) sono quelli di cui parli più spesso o che hanno scadenze imminenti.

## 💬 Tab Chat

Interagisci direttamente con **The Butler**.

- Le tue parole vengono processate e salvate automaticamente nel grafo.
- Il Butler usa il contesto attivo del Connectome per darti risposte pertinenti e personalizzate.

## 🧹 Tab Gardener

Il Giardiniere si occupa della pulizia del grafo.

- **Merge Suggeriti**: Se il sistema trova doppioni (es: "B&B" e "Bed and Breakfast"), ti chiederà se vuoi fonderli.
- **Maintenance**: Un clic per aggiornare le scadenze e applicare il decadimento temporale (oblio) alle informazioni vecchie.

## 📂 Tab Documents (Document Manager)

Questa è la tua anagrafe delle fonti.

- **Upload**: Trascina file `.txt` o `.md` per l'ingestione massiva.
- **Archiving**: I documenti vengono salvati fisicamente in `data/storage/documents/`.
- **Deep Delete**: Se elimini un documento, Mnemosyne rimuove sia il file fisico sia tutti i nodi associati nel grafo per non lasciare "rumore".

---
*Vuoi usare Mnemosyne con app esterne? Vedi [[User_Integrations]].*
