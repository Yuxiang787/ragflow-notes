# 08 — API Layer & Backend Patterns

## Flask Blueprint Structure

The backend is a Flask app where each domain has its own Blueprint:

| Blueprint file | Prefix | Domain |
|---------------|--------|--------|
| `api/apps/kb_app.py` | `/v1/knowledgebase` | Knowledge bases |
| `api/apps/document_app.py` | `/v1/document` | Documents |
| `api/apps/dialog_app.py` | `/v1/conversation` | Chat / QA |
| `api/apps/canvas_app.py` | `/v1/canvas` | Agent workflows |
| `api/apps/file_app.py` | `/v1/file` | File uploads |
| `api/apps/llm_app.py` | `/v1/llm` | LLM config |
| `api/apps/chunk_app.py` | `/v1/chunk` | Chunk operations |
| `api/apps/evaluation_app.py` | `/v1/evaluation` | Evaluation runs |

Entry point: `api/ragflow_server.py` registers all blueprints.

---

## Service Layer Pattern

Routes are thin — they validate input and call a service. Services contain all business logic.

```
Route handler (apps/*.py)
    │  extract params, auth check
    ▼
Service (db/services/*.py)
    │  business logic, DB queries
    ▼
DB model (db/db_models.py)  ← Peewee ORM
    │
    ▼
MySQL
```

**Never put SQL or business logic directly in route handlers.** Always go through the service layer.

---

## Database (Peewee ORM)

Models are in `api/db/db_models.py`. Peewee is a lightweight ORM (simpler than SQLAlchemy).

```python
class Document(DataBaseModel):
    id = CharField(max_length=32, primary_key=True)
    kb_id = CharField(max_length=32)
    name = CharField(max_length=255)
    ...
```

Queries look like:
```python
Document.select().where(Document.kb_id == kb_id)
```

---

## Authentication

- Session-based auth for the web UI
- API key auth for SDK/external access
- Auth check decorators on route handlers (look for `@login_required` or similar in `api/common/`)

---

## Task Queue (Celery + Redis)

Long-running operations (document ingestion, re-indexing) run as async Celery tasks:

1. Route handler creates a task record in MySQL and enqueues a Celery task
2. Worker picks it up, runs the pipeline, updates the task record with status/progress
3. Frontend polls for status

**Where to look**: `rag/svr/` for worker/task definitions.

---

## Error Handling Convention

Services raise exceptions; route handlers catch them and return JSON error responses. The pattern is consistent — don't let exceptions bubble up to Flask's default handler.

---

## REST API vs. SDK API

- `api/apps/` — REST API consumed by the web UI
- `api/apps/sdk/` — SDK-specific endpoints with slightly different contracts
- `sdk/python/` — Python SDK that wraps the SDK endpoints
- `sdk/` or `example/` — Usage examples

---

## MCP Server

`mcp/` exposes RAGFlow functionality as an MCP (Model Context Protocol) server, allowing AI assistants like Claude to directly query knowledge bases. The MCP server configuration is managed via `api/db/services/mcp_server_service.py`.

---

## Key Files for a Backend Feature

When adding a new backend feature:

1. **Route**: add endpoint to the relevant `api/apps/*.py`
2. **Service method**: add logic to `api/db/services/*_service.py`
3. **DB model**: add fields to `api/db/db_models.py` if schema changes
4. **Migration**: add a migration script (check existing pattern in the codebase)
5. **Test**: add to `test/` following existing test patterns
