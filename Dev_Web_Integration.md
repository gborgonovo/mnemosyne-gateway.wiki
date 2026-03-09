# Integration Guide: Mnemosyne as a Cognitive Memory Layer

This guide is intended for developers who wish to use **Mnemosyne** as a semantic memory engine and knowledge base for web applications, while keeping structured data (e.g., users, permissions, sessions) on a traditional SQL database (PostgreSQL, MySQL, etc.).

## 🏗️ Recommended Hybrid Architecture

The "Best Practice" approach involves a clear separation of responsibilities:

1. **Relational Database (SQL)**: Handles structured entities, fixed relationships, and transactional data.
    * *Examples*: `Users`, `Organizations`, `SubscriptionPlans`, `AuditLogs` tables.
2. **Mnemosyne (Graph Memory)**: Handles unstructured knowledge, AI insights, and semantic connections.
    * *Examples*: Concepts extracted from documents, user notes, strategic goals, proactive suggestions ("The Butler").

### Mapping Between the Two Worlds

To link the two systems, save the SQL user or organization ID as a property or label within Mnemosyne nodes using the **Scopes** system.

---

## 🔌 API Connection

Mnemosyne exposes a REST interface (default port `4002`) that acts as a bridge to the Neo4j graph and language models.

### 1. Authentication and Scoping

Every call must include the `X-API-Key` header (if configured).
Use the `scope` parameter to isolate data:

* `Public`: Knowledge shared by everyone.
* `Internal`: Company-wide knowledge.
* `Private`: Knowledge specific to a single `user_id` (map the SQL ID here).

### 2. Key Endpoints for the Frontend

#### A. Record Knowledge (Add Observation)

Instead of just saving a "note" to SQL, send it to Mnemosyne for analysis:

```http
POST /add?scope=user_123
Content-Type: application/json

{
  "content": "I'm working on project 'Alpha' and we decided to use React for the frontend."
}
```

*What happens*: Mnemosyne extracts "Project Alpha" and "React", links them, and increases their "attention" (heat).

#### B. Semantic Search

To retrieve related information without complex SQL queries:

```http
GET /search?q=frontend projects&scopes=user_123,Public
```

#### C. Proactive Briefing (The Butler)

To show the user what's relevant *now* in their workspace:

```http
GET /briefing?scopes=user_123
```

---

## 🛠️ Implementation Patterns (Node.js/Python Example)

### Sync Middleware

When a user creates a document in your SQL database, send a signal to Mnemosyne:

```javascript
// Example backend logic
async function handleUserNote(note) {
  // 1. Save to SQL for historical/textual record
  const sqlNote = await db.notes.create(note);
  
  // 2. Send to Mnemosyne for cognitive enrichment
  await axios.post(`${MNEMOSYNE_URL}/add`, {
    content: note.text
  }, {
    headers: { 'X-API-Key': process.env.MNEMOSYNE_KEY },
    params: { scope: `user_${note.userId}` }
  });
}
```

---

## 💡 Best Practices

1. **Don't Duplicate Data**: Don't save the user's email or password in Mnemosyne. Save only the unique ID as a reference in the scope.
2. **Use Scopes for Privacy**: Ensure your backend always filters the correct scopes based on the SQL user session.
3. **Leverage the Attention Model**: Instead of showing chronological lists, use the `/briefing` endpoint to show the "hottest" concepts Mnemosyne has detected.
4. **Document Management**: Use the `/ingest` endpoint to upload PDFs/Markdown. Mnemosyne will handle chunking and indexing automatically.

## 🚀 Next Steps

* Consult `gateway/http_server.py` for all available endpoints.
* Use the **MCP** tool if your application is a modern AI agent (e.g., based on Vercel AI SDK or LangChain).
