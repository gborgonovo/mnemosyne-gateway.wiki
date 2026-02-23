# User Guide: Getting Started

Benvenuto in Mnemosyne. Questa guida ti aiuterà a configurare il tuo partner cognitivo locale in pochi minuti.

## 🛠️ Prerequisiti

Prima di iniziare, assicurati di avere installato:

1. **Python 3.10+**
2. **Docker** (per Neo4j)
3. **Ollama** (opzionale, per inferenza LLM locale)

## ⚡ Installazione Rapida

### 1. Clona il Repository

```bash
git clone https://github.com/gborgonovo/mnemosyne-gateway.git
cd mnemosyne-gateway
```

### 2. Configura il Database (Neo4j)

Mnemosyne usa Neo4j come memoria a grafo. Avvialo tramite Docker:

```bash
docker run -d --name mnemosyne-db -p 7474:7474 -p 7687:7687 \
-e NEO4J_AUTH=neo4j/your_password \
neo4j:latest
```

### 3. Setup Ambiente Python

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## 🚀 Avvio del Sistema

Mnemosyne è un sistema distribuito che include il Gateway e diversi Worker in background. Per avviare tutto in modo sicuro ed efficiente:

```bash
# Avvia Gateway, LLMWorker e BriefingWorker
./scripts/start.sh
```

Per fermare il sistema:

```bash
./scripts/stop.sh
```

## 🚦 Verifica dello Stato

Puoi verificare che tutto sia operativo aprendo il browser alla pagina di stato del Gateway:
[http://localhost:4001/status](http://localhost:4001/status)

---
*Ora che il sistema è attivo, impara a usarlo tramite la [[User_Dashboard_Guide]].*
