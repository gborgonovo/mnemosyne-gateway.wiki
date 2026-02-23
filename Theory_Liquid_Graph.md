# The Liquid Graph (Attention Model)

The heart of Mnemosyne is not linguistic, but topological. At the center of the system is a **graph attention model** that simulates the flow of human thought.

## The Concept of "Heat" (Activation)

Inspired by the *"Attention is All You Need"* paradigm, Mnemosyne elevates attention from the level of individual tokens (words) to the level of concepts (nodes).

### How it works

1. **Stimulation**: When you mention a topic (e.g., *"Mortgage"*) or upload a document, the corresponding node in the Connectome "heats up."
2. **Propagation**: Heat moves along relationships (`LINKED_TO`, `DEPENDS_ON`, `EVOKES`). If the "Mortgage" node is hot, the associated "B&B" node will start to vibrate.
3. **Initiative Thresholds**: When a node exceeds a critical threshold, Mnemosyne understands that the topic has become the center of your attention and can take initiative.

## The Phenomenon of Decay (Lethe)

Nothing stays hot forever. Mnemosyne implements a **Differential Decay Model**:

- **General Topics**: Cool down quickly to make room for new thoughts.
- **Goals & Tasks**: Cool down more slowly, maintaining long-term vision.
- **Persistent Nodes**: Marked to never cool down, representing the pillars of your digital identity.

## The Graph as a Living Entity

Unlike a traditional database, a record in Mnemosyne has an **energetic charge**. This transforms the Connectome into a "Liquid Graph" where the shape of your knowledge changes dynamically based on what is relevant to you *specifically at that moment*.

```mermaid
graph TD
    A[Subject/Prompt] -->|Stimulates| B(Central Node)
    B -->|Propagates Heat| C(Related Nodes)
    C -->|Threshold Activation| D{The Butler}
    D -->|Initiative| E[Briefing / Suggestion]
    B -.->|Temporal Decay| F[Forgetfulness/Dormancy]
```

---
*Discover how to interact with this graph in the [[User_Dashboard_Guide]].*
