# 01 — System Architecture

## What RAGFlow Does

RAGFlow lets you upload documents, parse them into semantic chunks, index those chunks, and then answer natural-language questions against them via LLMs. It extends basic RAG with:

- Deep document understanding (layout-aware PDF parsing, OCR)
- Multiple retrieval strategies (keyword, vector, hybrid, GraphRAG, RAPTOR)
- A visual agent/workflow builder ("Canvas")
- Multi-tenant knowledge bases with configurable chunking strategies

---

## Top-Level Directory Map

```
ragflow/
├── api/            # Flask HTTP API server
│   ├── apps/       # Blueprint route handlers (one file per domain)
│   └── db/
│       ├── db_models.py     # ORM models (MySQL via Peewee)
│       └── services/        # Business logic layer
├── deepdoc/        # Document parsing (PDF, DOCX, Excel, OCR, layout)
│   ├── parser/     # Format-specific parsers
│   └── vision/     # Layout detection, table recognition, OCR
├── rag/            # Core RAG pipeline
│   ├── llm/        # Model abstraction layer
│   ├── flow/       # Chunking, tokenization, pipeline steps
│   ├── graphrag/   # Knowledge graph construction & querying
│   └── nlp/        # Text utilities, tokenizers
├── agent/          # Visual workflow engine ("Canvas")
│   ├── component/  # Nodes: LLM, retrieval, switch, loop, etc.
│   └── templates/  # Pre-built workflow templates
├── web/            # React/TypeScript frontend
├── common/         # Shared abstractions (doc store, data sources)
├── docker/         # Docker Compose configs, nginx, env templates
├── sdk/            # Python & JS client SDKs
└── test/           # API, SDK, and integration tests
```

---

## Data Stores

| Store | Purpose |
|-------|---------|
| **MySQL** | Metadata: users, knowledge bases, documents, conversations, canvases |
| **Elasticsearch / Infinity** | Full-text + vector index of chunks (`DOC_ENGINE` in `.env`) |
| **Redis** | Session cache, task queues (Celery) |
| **MinIO** | Binary file storage (uploaded PDFs, images, etc.) |

---

## Request Flow — Question Answering

```
Browser / SDK
    │
    ▼
api/apps/dialog_app.py          ← HTTP route
    │
    ▼
api/db/services/dialog_service.py   ← conversation logic
    │
    ▼
rag/flow/                           ← retrieval pipeline
  ├── embed query (rag/llm/embedding_model.py)
  ├── search ES/Infinity (common/doc_store/)
  ├── rerank (rag/llm/rerank_model.py)
  └── build prompt + call LLM (rag/llm/chat_model.py)
    │
    ▼
Streamed response → browser
```

---

## Request Flow — Document Ingestion

```
File upload → api/apps/document_app.py
    │
    ▼
api/db/services/document_service.py  ← saves metadata to MySQL
MinIO                                 ← saves binary
    │
    ▼
Celery task queue (Redis)
    │
    ▼
deepdoc/parser/<format>_parser.py    ← extract text + layout
    │
    ▼
rag/flow/<chunking_strategy>.py      ← split into chunks
    │
    ▼
rag/llm/embedding_model.py           ← embed chunks
    │
    ▼
Elasticsearch / Infinity             ← index chunks
```

---

## Key Configuration

- `docker/.env` — switches DOC_ENGINE, sets API keys
- `docker/service_conf.yaml.template` — connection strings for all services
- `conf/models/` — per-model capability declarations

---

## Next Steps

- See [02-document-pipeline.md](02-document-pipeline.md) for the full parsing → chunking → indexing path.
- See [03-rag-retrieval.md](03-rag-retrieval.md) for the query → retrieval → generation loop.
