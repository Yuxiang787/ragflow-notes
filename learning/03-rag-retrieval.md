# 03 — RAG Retrieval & Generation

## The Core Loop

```
User question
    │
    ▼
1. Embed question        (embedding_model.py)
    │
    ▼
2. Retrieve candidates   (common/doc_store/ → ES or Infinity)
    │  ├── vector search (ANN on dense vectors)
    │  └── keyword search (BM25 on raw text)
    │
    ▼
3. Rerank                (rerank_model.py) — optional cross-encoder scoring
    │
    ▼
4. Build prompt          (rag/prompts/ or dialog_service.py)
    │
    ▼
5. Call LLM              (rag/llm/chat_model.py) — streaming response
    │
    ▼
6. Return answer + citations to user
```

---

## Retrieval Modes

RAGFlow supports four retrieval strategies, configured per-knowledge-base dialog:

| Mode | How it works |
|------|-------------|
| **Hybrid** (default) | Weighted combination of vector + BM25 scores |
| **Semantic** | Pure vector ANN search |
| **Keyword** | Pure BM25 (good for exact matches) |
| **GraphRAG** | Query → entity extraction → graph traversal + chunk retrieval |

---

## Key Code Paths

### Query time

- **Route**: `api/apps/dialog_app.py` → `POST /v1/conversation/completion`
- **Service**: `api/db/services/dialog_service.py` — orchestrates retrieval, history, prompt
- **Search**: `api/db/services/search_service.py` — ES/Infinity query construction
- **Embedding at query time**: same `rag/llm/embedding_model.py` used during ingestion

### Reranking

`rag/llm/rerank_model.py` wraps cross-encoder models. Reranking is optional and configured per dialog. It re-scores the top-N candidates from the initial retrieval before passing to the LLM.

### Prompt construction

The system prompt includes:
- Retrieved chunks with source citations
- Conversation history (trimmed to fit context window)
- A configurable system instruction

---

## Hybrid Search Score Fusion

RAGFlow uses **Reciprocal Rank Fusion (RRF)** to merge vector and keyword rankings. Each result gets `1 / (rank + k)` from each list; scores are summed. This avoids scale mismatch between cosine similarity and BM25 scores.

**Where to look**: `api/db/services/search_service.py` — the merge logic is there.

---

## Streaming

Answers stream via **Server-Sent Events (SSE)** from the Flask backend. The frontend connects to the SSE endpoint and appends tokens as they arrive.

- SSE endpoint: `api/apps/dialog_app.py`
- Frontend consumer: `web/src/hooks/` (look for chat/conversation hooks)

---

## Citations

Each retrieved chunk carries its source document ID and page/position. The LLM is instructed to reference chunks by index. The frontend maps these indices back to document metadata for display.

---

## Things to Experiment With

- Change `top_n` and reranker settings on a dialog to see retrieval quality shift.
- Enable GraphRAG chunking on a knowledge base and compare answers to hybrid mode.
- Add logging to `search_service.py` to print the raw ES query — this teaches you what the hybrid search is actually sending.

---

## Next: GraphRAG

For the knowledge-graph retrieval mode, see [07-graphrag.md](07-graphrag.md).
