# Developer Guide: Utility Scripts

The `scripts/` directory contains essential tools for managing the lifecycle, maintenance, and data of the Mnemosyne ecosystem. These scripts are designed to be run from the project root.

---

## 1. Lifecycle Management

These scripts manage the background processes (Gateway and Workers).

### 1.1 `start.sh`

**Purpose**: Starts all core Mnemosyne components in background mode using `nohup`.

- **Processes started**:
  - `gateway/http_server.py` (Port 4001)
  - `workers/llm_worker.py`
  - `workers/briefing_worker.py`

- **Output**: Logs are directed to `logs/*.log` and PIDs are saved in `logs/*.pid`.

### 1.2 `stop.sh`

**Purpose**: Gracefully shuts down all Mnemosyne processes.

- **Robustness**:
  - Attempts to kill processes via PID files.
  - **Fallback**: Uses `lsof` to find and terminate any process still holding port **4001**.
  - **Cleanup**: Uses `pkill` as a final measure to ensure no zombie workers remain.

### 1.3 `restart.sh`

**Purpose**: Performs a clean restart of the entire system.

- **Workflow**: `stop.sh` -> `sleep 1` -> `start.sh` -> `sleep 5` -> `curl health check`.
- **Validation**: Automatically performs a `GET /status` call and displays the JSON result to confirm the system is ready and correctly configured (e.g., verifying if the LLM provider is OpenAI or Ollama).

### 1.4 `monitor.sh` [NEW]

**Purpose**: A comprehensive terminal control panel for Mnemosyne.

- **Status Check**: Verifies if the Gateway and Workers are running via PID files.
- **Connectivity**: Checks if the API is reachable and reports the status of Neo4j and LLM providers.
- **Graph Stats**: Queries the `/stats` endpoint to show total nodes, relationships, and graph density.
- **Learning Queue**: Checks for pending observations waiting in `data/queue/`.
- **Live Logs**: Shows the last few lines of `gateway.log` and `llm_worker.log` for quick debugging.

---

## 2. Data & Connectome Management

These tools handle the Neo4j graph data and maintenance.

### 2.1 `backup.sh`

**Purpose**: Creates a timestamped JSON export of the entire Connectome.

- **Storage**: Backups are saved in `data/backups/connectome_YYYYMMDD_HHMMSS.json`.
- **Convenience**: Creates a symbolic link `data/backups/latest.json` pointing to the most recent backup.

### 2.2 `restore.sh`

**Purpose**: Restores the graph from a JSON backup.

- **Usage**:
  - `./scripts/restore.sh`: Interactive mode, shows available backups and defaults to `latest.json`.
  - `./scripts/restore.sh <file_path>`: Restores from a specific file.

- **Safety**: Always asks for user confirmation before proceeding.

### 2.3 `manage_db.py` (Python Utility)

**Purpose**: The underlying engine for database administrative tasks.

- **Commands**:
  - `python3 scripts/manage_db.py backup --file <path>`
  - `python3 scripts/manage_db.py restore --file <path>`
  - `python3 scripts/manage_db.py clear`: **DANGER** - Wipes the entire database after confirmation.

---

## 3. Maintenance & Repairs

### 3.1 `backfill_embeddings.py`

**Purpose**: Iterates through all existing nodes in the graph and generates vector embeddings for those missing them. Essential after switching embedding models or importing data without embeddings.

### 3.2 `workers/gardener.py` (Manual Run)

**Purpose**: Manually triggers Graph Hygiene cycles (deduplication, decay, etc.) without waiting for the background scheduler.

- **Usage**:

  ```bash
  python3 workers/gardener.py
  ```

- **Features**:

  - One-off execution.
  - Automatically initializes indexes and configuration.
  - Useful for debugging similarity logic or forcing cleanup after bulk imports.

### 3.3 `fix_remote_scopes.py`

**Purpose**: Utility to fix or migrate scope labels on nodes, ensuring hierarchical visibility works correctly after architectural changes.

---

*For more information on the Gateway API, see [[Dev_Gateway_FastAPI]].*
