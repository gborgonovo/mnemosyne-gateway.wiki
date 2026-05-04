# The Story of Mnemosyne

Welcome to the heart of this project. Mnemosyne was not born in a lab, but from a pragmatic gap encountered during the renovation of a countryside house destined to become a B&B.

## 1. The Dream and the Gap

The classic "back and forth" with Large Language Models (LLMs) suffers from a form of **procedural amnesia**. Every session is a restart from scratch. Mnemosyne was born to fill this void, transforming the AI from a reactive tool into a **cognitive partner**.

The goal was to create a system capable of:

- **Continuity of thought** across weeks.
- **Historical memory** of decisions made.
- **Proactive initiative**, offering insights when "felt" as relevant by the context.

## 2. Mnemosyne vs The Butler

To realize this vision, the system is divided into two entities:

- **Mnemosyne (The Silent Brain)**: The infrastructure. A *Liquid Graph* (Connectome) built on KùzuDB and ChromaDB that manages semantic heat, connections, and temporal decay.
- **The Butler (The Voice)**: The relational layer. The personality that translates the state of the graph into human interactions, acting as an MCP server or via the Gateway.

## 3. From App to Middleware

Initially conceived as a monolith, Mnemosyne has evolved into a **Headless Cognitive Middleware**. It is a distributed ecosystem where:

- A **Gateway (FastAPI)** coordinates traffic.
- Asynchronous **Workers** extract facts and generate briefings.
- A **Knowledge Queue** ensures the system can "think" without blocking the conversation.

---
*This narrative reflects the project vision as of February 2026. For more on the philosophy of the name, see [[Theory_Semantic_Gland]].*
