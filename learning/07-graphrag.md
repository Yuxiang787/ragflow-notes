# 07 — GraphRAG

## What Problem It Solves

Standard RAG retrieves chunks that are semantically similar to the query. This works well for local questions ("what does section 3 say?") but poorly for global questions ("what are the main themes across all documents?") or relational questions ("how does concept A relate to concept B?").

GraphRAG builds a **knowledge graph** during ingestion — entities (people, places, concepts) become nodes; relationships become edges. At query time, graph traversal supplements chunk retrieval.

---

## Ingestion Phase: Graph Construction

When a knowledge base uses the `knowledge_graph` chunking strategy, the pipeline:

1. **Extracts entities and relations** from each chunk using an LLM
2. **Resolves duplicates** — "NVIDIA" and "Nvidia" are merged into one node (`entity_resolution.py`)
3. **Stores the graph** — nodes and edges go into Elasticsearch alongside regular chunks

Key files:
- `rag/graphrag/utils.py` — entity/relation extraction prompts and LLM calls
- `rag/graphrag/entity_resolution.py` — deduplication / merging of entity mentions
- `rag/graphrag/entity_resolution_prompt.py` — the LLM prompt for resolution

---

## Query Phase: Graph-Augmented Retrieval

When a user asks a question against a GraphRAG knowledge base:

1. **Query analysis** — `rag/graphrag/query_analyze_prompt.py` prompts the LLM to extract entities from the question
2. **Graph search** — `rag/graphrag/search.py` finds those entities in the graph, traverses edges to find related entities and their source chunks
3. **Merge with chunk retrieval** — graph-found chunks are combined with vector/keyword retrieval results
4. **Generate answer** — combined context sent to LLM

---

## Graph vs. RAPTOR

Both aim to answer questions that require synthesizing across chunks, but differently:

| | GraphRAG | RAPTOR |
|--|---------|--------|
| Structure | Explicit entity-relation graph | Hierarchical summaries |
| Strength | Relational / multi-hop questions | Broad thematic questions |
| Cost | Expensive LLM calls at ingestion | Moderate LLM calls at ingestion |
| Query overhead | Graph traversal | Standard retrieval on summary chunks |

---

## Key Files

| File | Purpose |
|------|---------|
| [rag/graphrag/utils.py](../rag/graphrag/utils.py) | Core extraction and graph operations |
| [rag/graphrag/search.py](../rag/graphrag/search.py) | Query-time graph traversal |
| [rag/graphrag/entity_resolution.py](../rag/graphrag/entity_resolution.py) | Entity deduplication |
| [rag/graphrag/entity_resolution_prompt.py](../rag/graphrag/entity_resolution_prompt.py) | LLM prompt for resolution |
| [rag/graphrag/query_analyze_prompt.py](../rag/graphrag/query_analyze_prompt.py) | LLM prompt for query entity extraction |

---

## Things to Try

- Enable GraphRAG on a small knowledge base (< 20 docs) — watch the ingestion logs to see entity extraction.
- Ask a relational question ("how are X and Y connected?") and compare answers with vs. without GraphRAG.
- Read `entity_resolution.py` — it's one of the more interesting algorithms in the repo.
