# User Guide: Obsidian Integration

One of the greatest benefits of Mnemosyne v0.3's **File-First** architecture is its native compatibility with **Obsidian**. Instead of using a custom dashboard, you can use Obsidian as your primary window into your knowledge.

## Setup

1. **Open your Knowledge Folder**: In Obsidian, click "Open folder as vault" and select the `knowledge/` directory in the Mnemosyne root.
2. **Indexing**: You don't need to do anything else. As you browse and edit your notes in Obsidian, Mnemosyne's **File Watcher** will automatically update the AI indices (Kùzu and Chroma) in the background.

## Key Features

### 1. Wikilinks as Neural Pathways
When you create a link using `[[Link Name]]` in Obsidian, Mnemosyne interprets this as a relationship in the cognitive graph. 
- If you talk about "Note A" and it has a link to "Note B", "Note B" will receive **Thermal Propagation** (calore) and will be more likely to be suggested by the Butler.

### 2. Frontmatter as Metadata
Mnemosyne reads the YAML frontmatter of your Obsidian notes to categorize them:
```yaml
---
type: Project
status: Active
scope: Private
---
```
- **type**: Topic (default), Project, Task, Goal.
- **scope**: Private, Internal, Public.

### 3. Local-First Sovereignty
Your notes are just files. You can use standard Obsidian plugins (like Dataview, Periodic Notes, or Canvas) alongside Mnemosyne. Mnemosyne provides the "AI layer" on top of your existing files without modifying their core content (except for automated status updates if requested via an AI agent).

## Suggested Workflow

1. Keep Obsidian open for your daily writing and planning.
2. Let Mnemosyne run in the background (`file_watcher.py` and `mcp_server.py`).
3. Use an AI Agent (like OpenClaw or Claude) to ask questions about your knowledge. The Agent will read your Obsidian notes and respect the links you've created.

---
*For a more detailed technical view, see [[Dev_Architecture_Overview]].*
