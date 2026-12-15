# PDF RAG Agent

FastAPI service around a LangGraph agent that answers questions from uploaded PDFs and
falls back to web search when the knowledge base isn't enough.

```
router ──► rag_lookup ──► (judge: sufficient?) ──► answer
   │                              └─ no ──► web_search ──► answer
   ├──► web_search ──► answer
   ├──► answer
   └──► end (greetings / small talk)
```

- **router** – an LLM picks `rag` / `web` / `answer` / `end` (web is blocked when the client disables it)
- **rag_lookup** – top-5 chunks from Pinecone, then an LLM judge decides if they're sufficient
- **web_search** – Tavily
- **answer** – Groq LLM answers from the gathered context
- `/chat/` returns the answer plus a per-node trace of what the agent did

**Stack:** FastAPI · LangGraph · Groq · Pinecone · HuggingFace embeddings (MiniLM) · Tavily

## Run

```bash
pip install -r requirements.txt
cp .env.example .env        # fill in GROQ / TAVILY / PINECONE keys
cd backend
uvicorn main:app --reload
```

| Endpoint | Purpose |
|---|---|
| `POST /upload-document/` | upload a PDF → chunk → embed → Pinecone |
| `POST /chat/` | `{"session_id": "...", "query": "...", "enable_web_search": true}` |
| `GET /health` | health check |

## Notes
- Conversation state uses LangGraph's in-memory checkpointer, so it resets on restart.
- The Pinecone index is created automatically on first use (384 dims, cosine).
