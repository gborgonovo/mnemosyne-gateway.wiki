# User Guide: Getting Started

Welcome to Mnemosyne. This guide will help you set up your local cognitive partner in a few minutes.

## 🛠️ Prerequisites

Before starting, ensure you have the following installed:

1. **Python 3.10+**
2. **Docker** (for Neo4j)
3. **Ollama** (optional, for local LLM inference)

## ⚡ Quick Setup

### 1. Clone the Repository

```bash
git clone https://github.com/gborgonovo/mnemosyne-gateway.git
cd mnemosyne-gateway
```

### 2. Configure the Database (Neo4j)

Mnemosyne uses Neo4j as its graph memory. Start it via Docker:

```bash
docker run -d --name mnemosyne-db -p 7474:7474 -p 7687:7687 \
-e NEO4J_AUTH=neo4j/your_password \
neo4j:latest
```

### 3. Setup Environment

```bash
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 4. Configuration & Secrets

Mnemosyne uses a hybrid configuration system:

1. **`config/settings.yaml`**: Main system architecture and thresholds.
2. **`.env`**: (Optional) Sensitive keys like `OPENAI_API_KEY`.

**Set up your secrets**:

```bash
echo "OPENAI_API_KEY=your_key_here" > .env
```

### 5. LLM Provider Modes

Mnemosyne supporta 4 diverse modalità per i provider LLM (configurabili separatamente per `butler` e `embeddings` in `settings.yaml`):

| Modalità | Descrizione | Requisiti |
| :--- | :--- | :--- |
| **`mock`** | Ideale per test e sviluppo veloce. Restituisce risposte predefinite e vettori deterministici senza chiamare nessuna AI esterna. | Nessuno. |
| **`ollama`** | Esecuzione locale tramite Ollama. Massima privacy e nessun costo. | Ollama installato e model pulled (es. `ollama pull qwen2.5-coder`). |
| **`openai`** | Utilizzo dell'API ufficiale di OpenAI. Massima potenza e zero carico locale. | `OPENAI_API_KEY` configurata nel file `.env`. |
| **`remote`** | Connessione a qualsiasi endpoint compatibile con OpenAI (es. DeepSeek, vLLM, Azure). | Un `base_url` valido e l'eventuale API Key corrispondente. |

**Enable Vector Search**:
La ricerca semantica è ora gestita dal blocco `llm.embeddings`. Assicurati che `enabled: true` sia presente e che il provider scelto sia correttamente configurato.

## 🚀 Running the System

Mnemosyne is a distributed system including a Gateway and several background Workers. To start everything safely and efficiently:

```bash
# Starts Gateway, LLMWorker, and BriefingWorker
./scripts/start.sh
```

To stop the system:

```bash
./scripts/stop.sh
```

## 🚦 Check Status

You can verify that everything is running by opening the Gateway status page in your browser:
[http://localhost:4001/status](http://localhost:4001/status)

## 🛡️ Security (Optional)

If you plan to access Mnemosyne from a different server or the internet:

1. Create your key file: `cp config/api_keys.yaml.example config/api_keys.yaml`
2. Edit `config/api_keys.yaml` to set your secrets.
3. Use the header `X-API-Key: your_key` in your requests.

---
*Now that the system is active, learn how to use it through the [[User_Dashboard_Guide]].*
