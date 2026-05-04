# User Guide: Getting Started (v03)

Welcome to Mnemosyne. The setup is minimal because the system is **File-First and Serverless** — no external databases or cloud services required.

## Prerequisites

1. **Python 3.10+** (Python 3.12 recommended)
2. **Git**
3. **Obsidian** (optional but recommended as your editor)

---

## Quick Setup

### 1. Clone the Repository
```bash
git clone https://github.com/gborgonovo/mnemosyne-gateway.git
cd mnemosyne-gateway
```

### 2. Setup Environment
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 3. Configure
```bash
cp config/settings.yaml.template config/settings.yaml
cp config/api_keys.yaml.example config/api_keys.yaml
```

Edit `config/api_keys.yaml` to set your API key. Edit `config/settings.yaml` to configure LLM mode (defaults to `mock` — no LLM needed to start).

### 4. Create your Knowledge Base
```bash
mkdir knowledge
```

This is where you store your Markdown files. You can also point Obsidian to this folder.

---

## Running the System

```bash
./scripts/start.sh
```

This starts the Gateway (HTTP + MCP) in the background. The File Watcher runs inside the Gateway process.

### Verify
```bash
curl http://localhost:4001/status
```

Or run the diagnostic tool:
```bash
python3 gateway/diagnostic.py
```

---

## Proactive Briefing
To see what's currently "hot" in your memory:
```bash
python3 workers/briefing_worker.py
```

---

## Connecting to Claude.ai

Add Mnemosyne as a remote MCP server in your Claude.ai settings:
- **URL**: `https://your-server/sse`
- **Header**: `X-API-Key: your_key_here`

See [[User_Integrations]] for detailed connection instructions.

---
*Now that your kernel is active, discover more about [[User_Obsidian_Integration]].*
