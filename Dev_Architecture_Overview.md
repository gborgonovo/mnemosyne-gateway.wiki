# Developer Guide: Architecture Overview

Mnemosyne is designed with a **Distributed Micro-Kernel** architecture. The goal is to keep the system core (the graph) lightweight and agnostic to language models (LLMs), delegating heavy lifting to specialized workers.

## Fundamental Components

1. **Micro-Kernel (Core)**: Manages the Neo4j database and the attention model (semantic heat). It is written in pure Python and does not depend on LLMs.
2. **Gateway (FastAPI)**: The central entry point. Coordinates HTTP requests, manages visibility scopes, and acts as an Event Bus.
3. **Distributed Workers**:
   - **LLMWorker**: Handles asynchronous entity and relationship extraction.
   - **BriefingWorker**: Generates proactive suggestions when the graph is "hot."
   - **Gardener**: Performs asynchronous hygiene and maintenance tasks.
4. **Knowledge Queue**: A persistent queue ensuring no information is lost during load peaks or model restarts.

## Flow Diagram

```mermaid
graph LR
    User[User/Agent] -->|HTTP/MCP| GW[Gateway]
    GW -->|Sends Observation| KQ[Knowledge Queue]
    KQ -->|Poll| LW[LLM Worker]
    LW -->|Writes Facts| CC[Connectome - Neo4j]
    CC -->|Notifies Heat| GW
    GW -->|Initiative| User
    GW -.->|Sends Context| User
```

## Network Distribution

Mnemosyne is a multi-port environment:

- **4001**: **Main Gateway** (FastAPI)
- **8501**: **Dashboard** (Streamlit)
- **7687/7474**: **Neo4j** (Bolt / Browser)
- **11434**: **LLM Backend** (Ollama)

---
*For details on the communication protocol, see [[Dev_Gateway_FastAPI]].*
