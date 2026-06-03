# RAGFlow Learning Guide

A structured path for understanding the RAGFlow codebase — from high-level concepts down to individual subsystems.

## Index

| Guide | What you'll learn |
|-------|------------------|
| [01-architecture.md](01-architecture.md) | System overview, data flow, component relationships |
| [02-document-pipeline.md](02-document-pipeline.md) | How documents go from upload → chunks → searchable |
| [03-rag-retrieval.md](03-rag-retrieval.md) | How queries retrieve chunks and generate answers |
| [04-agent-system.md](04-agent-system.md) | The canvas/workflow agent system |
| [05-llm-abstractions.md](05-llm-abstractions.md) | LLM/embedding/reranker model layer |
| [06-frontend.md](06-frontend.md) | React frontend structure and state management |
| [07-graphrag.md](07-graphrag.md) | Knowledge graph construction and graph-based retrieval |
| [08-api-layer.md](08-api-layer.md) | Flask API, blueprints, DB services pattern |

## Suggested Learning Order

1. Read `01-architecture.md` first — the big picture prevents confusion later.
2. Follow the document pipeline (`02`) to understand what the system stores.
3. Then see how retrieval works (`03`) — that's the core RAG loop.
4. Explore agents (`04`) and LLM abstraction (`05`) based on your interest.
5. Dip into frontend (`06`) only if you'll touch UI code.
6. GraphRAG (`07`) and API details (`08`) are reference material.

---

## Backend Engineering Deep-Dive Series

A second series focused on production engineering: concurrency, reliability, observability, and security. Each guide includes current-state analysis **and** industry best practices with concrete improvement suggestions.

| Guide | What you'll learn |
|-------|------------------|
| [BE-01: Server Architecture](backend-engineering/BE-01-server-architecture.md) | Quart/asyncio server, blueprint registration, startup sequence, process model |
| [BE-02: Concurrency & Task Queue](backend-engineering/BE-02-concurrency-task-queue.md) | Redis Streams, consumer groups, Semaphore design, Lua atomic scripts |
| [BE-03: Database Layer](backend-engineering/BE-03-database-layer.md) | Peewee ORM, retrying connection pools, dual-store pattern, distributed locks |
| [BE-04: Stability & Fault Tolerance](backend-engineering/BE-04-stability-fault-tolerance.md) | Process restart, signal handling, global error handlers, graceful degradation |
| [BE-05: Observability](backend-engineering/BE-05-observability.md) | Logging infrastructure, task progress tracking, runtime diagnostics |
| [BE-06: Security](backend-engineering/BE-06-security.md) | Auth (JWT/API token), SSRF guard with DNS pinning, rate limiting, input validation |
| [BE-07: LLM Integration](backend-engineering/BE-07-llm-integration.md) | Model abstraction, error classification, retry with jitter, model family policies, streaming |
| [BE-08: Configuration Management](backend-engineering/BE-08-configuration.md) | Config source hierarchy, env vars reference, secret key sharing, init flow |

### Suggested Reading Order for Backend Engineers

1. **BE-01** → understand the runtime process model before diving into any other layer
2. **BE-02** → the task queue is the backbone of all async operations
3. **BE-03** → dual-store architecture is unique and critical to understand
4. **BE-06** → security baseline before touching any auth or HTTP code
5. **BE-04**, **BE-05**, **BE-07**, **BE-08** → in any order based on interest
