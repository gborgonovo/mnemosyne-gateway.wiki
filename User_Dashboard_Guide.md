# User Guide: Dashboard Guide

The Mnemosyne Dashboard is the control panel for your extended mind. You can access it by running Streamlit:

```bash
./.venv/bin/streamlit run interface/app.py
```

## 🕸️ Connectome Tab (Graph Visualizer)

In this section, you can graphically explore your memory.

- **Search**: Enter a node name (e.g., "House Project") to center the graph. You will see semantic connections and link strengths.
- **Dynamics**: The "hottest" (most active) nodes are those you speak about most often or that have upcoming deadlines.

## 💬 Chat Tab

Interact directly with **The Butler**.

- Your words are processed and automatically saved in the graph.
- The Butler uses the active context from the Connectome to provide relevant and personalized responses.

## 🧹 Gardener Tab

The Gardener takes care of graph hygiene.

- **Suggested Merges**: If the system finds duplicates (e.g., "B&B" and "Bed and Breakfast"), it will ask if you want to merge them.
- **Maintenance**: One click to update deadlines and apply temporal decay (forgetting) to old information.

## 📂 Documents Tab (Document Manager)

This is your registry of sources.

- **Upload**: Drag and drop `.txt` or `.md` files for massive ingestion.
- **Archiving**: Documents are saved physically in `data/storage/documents/`.
- **Deep Delete**: If you delete a document, Mnemosyne removes both the physical file and all associated nodes in the graph to avoid "noise."

---
*Want to use Mnemosyne with external apps? See [[User_Integrations]].*
