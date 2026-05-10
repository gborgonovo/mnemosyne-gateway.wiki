# Developer Guide: Architecture Overview

Mnemosyne is designed with a **Hybrid File-First** architecture. The core principle is that human-readable files (Markdown) are the Source of Truth, while embedded databases act as a "RAM" for cognitive processing.

## Fundamental Components

1. **Source of Truth**: The `knowledge/` directory. All knowledge is stored here in Markdown files.
2. **File Watcher (Heartbeat)**: A daemon that monitors the `knowledge/` directory and synchronizes changes with the embedded indices.
3. **Embedded Indices (Cognitive RAM)**:
   - **KùzuDB**: Manages the Graph topology (Wikilinks) and the Thermal Attention Model (heat/activation).
   - **ChromaDB**: Manages Semantic Embeddings for vector-based retrieval.
4. **Thin Gateway (FastAPI)**: A lightweight entry point that coordinates HTTP/MCP requests and manages visibility scopes.
5. **MCP Server**: Implements the Model Context Protocol, allowing AI Agents to query and interact with the knowledge base.

## Flow Diagram

```mermaid
graph TD
    User([User / Obsidian]) -->|Writes File| FS[(knowledge/*.md)]
    FS -->|Watch Event| FW[File Watcher]
    FW -->|Sync Topology| KDB[(KùzuDB)]
    FW -->|Sync Vector| CDB[(ChromaDB)]
    FW -->|Enqueue if no relations:| EQ[Enrichment Queue]
    EQ -->|extract_entities| LLM[LLM Provider]
    LLM -->|writes relations: to file| FS

    Agent([AI Agent / OpenClaw]) -->|MCP Tool Call| GW[Gateway / MCP Server]
    GW <-->|Thermal Check| KDB
    GW <-->|Semantic Search| CDB
    GW -->|Read Content| FS
    GW -->|Final Answer| Agent
```

> File Watcher, Enrichment Queue/Thread, and LLM Provider all run **in-process** inside the Gateway (same Python process, no inter-process communication).

## Security & Scopes

Mnemosyne implements an authentication layer:

- **X-API-Key**: Requests to the Gateway must include this header (configured in `config/api_keys.yaml`).
- **YAML Scopes**: Visibility is determined by the `scope` metadata in the Markdown frontmatter (Private, Internal, Public).

## Gardener Cycle

The Gardener runs periodically (default: every hour) and performs three tasks in sequence:

1. **Differential decay**: each node loses heat proportional to time elapsed since last decay, at a rate specific to its type (Node ~11d half-life, Task ~64d, Goal ~4mo, Observation ~7d). Retroactively corrects for downtime.
2. **Dormant resurfacing**: nodes that were historically active (`interaction_count ≥ 5`) but have gone quiet receive a small boost (+0.05, capped at 0.25) to surface in the briefing.
3. **Semantic edge discovery**: for each hot node, queries ChromaDB for similar nodes (cosine similarity ≥ 0.85) and creates `SEMANTICALLY_RELATED` edges in KùzuDB. These edges participate in normal proximity propagation.

## Network Distribution

Mnemosyne is a lightweight environment:

- **4001**: **Main Gateway / MCP Server** (FastAPI)
- **Embedded**: **KùzuDB** and **ChromaDB** (No network port required, they live in `data/`)
- **11434**: **LLM Backend** (Ollama - optional, for agent logic)

---
*For details on the primary services, see [[Dev_Core_Modules]].*
