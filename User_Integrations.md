# User Guide: Integrations

Mnemosyne è progettato per essere un middleware "headless". Questo significa che puoi usarlo come memoria per molti altri agenti AI.

## 🤖 OpenClaw Integration

OpenClaw può usare Mnemosyne tramite il protocollo **MCP** o lo **HTTP Bridge**.

### Metodo HTTP Bridge (Skill)

1. Copia `integrations/openclaw/` nella cartella skill di OpenClaw.
2. Assicurati che il Gateway di Mnemosyne sia attivo sulla porta 4001.
3. OpenClaw userà i tool `add`, `query` e `briefing` per interagire con il tuo grafo.

### Metodo MCP (Configurazione Diretta)

Aggiungi Mnemosyne come server MCP nel tuo client (es. Claude Desktop o OpenClaw):

```json
{
  "mcpServers": {
    "mnemosyne": {
      "command": "/path/to/.venv/bin/python3",
      "args": ["/path/to/gateway/mcp_server.py"]
    }
  }
}
```

## 🌐 Open WebUI Integration

Puoi iniettare la memoria di Mnemosyne direttamente nelle tue chat di Open WebUI.

1. Vai in **Workspace -> Functions**.
2. Crea una nuova funzione incollando il contenuto di `integrations/open_webui/mnemosyne_function.py`.
3. Attiva il filtro nelle impostazioni del modello.
4. Ogni messaggio verrà arricchito dai "temi caldi" estratti da Mnemosyne.

## 🛡️ Knowledge Scopes: Privacy al centro

Ricorda che puoi differenziare la visibilità:

- **Public**: Dati accessibili a tutti gli agenti esterni.
- **Private**: I tuoi dati sensibili, accessibili solo tramite client autorizzati o Dashboard locale.

---
*Per i dettagli tecnici sull'architettura, consulta la [[Dev_Architecture_Overview]].*
