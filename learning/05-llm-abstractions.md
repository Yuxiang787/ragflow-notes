# 05 — LLM & Model Abstractions

## Why There's an Abstraction Layer

RAGFlow supports dozens of LLM providers (OpenAI, Anthropic, Ollama, Mistral, Baidu, etc.). Rather than scattering provider-specific code everywhere, all model calls go through a common interface in `rag/llm/`.

---

## Model Types

| File | Interface | Used for |
|------|-----------|---------|
| `rag/llm/chat_model.py` | `Base` → `chat()` | Text generation (answers) |
| `rag/llm/embedding_model.py` | `Base` → `encode()` | Chunk & query embedding |
| `rag/llm/rerank_model.py` | `Base` → `similarity()` | Cross-encoder reranking |
| `rag/llm/cv_model.py` | `Base` → `describe()` | Vision / image understanding |
| `rag/llm/ocr_model.py` | `Base` → `recognize()` | OCR |
| `rag/llm/tts_model.py` | `Base` → `tts()` | Text-to-speech |
| `rag/llm/sequence2txt_model.py` | `Base` → `transcribe()` | Speech-to-text (Whisper) |

---

## How Provider Classes Are Structured

Each model file contains a base class plus provider-specific subclasses:

```python
# Simplified pattern in chat_model.py
class Base:
    def chat(self, system, history, gen_conf):
        raise NotImplementedError

class GptTurbo(Base):          # OpenAI
    def chat(self, ...): ...

class Claude(Base):             # Anthropic
    def chat(self, ...): ...

class OllamaChat(Base):         # Local Ollama
    def chat(self, ...): ...
```

The right class is instantiated at runtime based on the user's LLM configuration stored in MySQL (`llm_service.py`).

---

## Provider Registry

`conf/models/` holds YAML files that declare:
- Which model IDs exist
- Their capabilities (vision, function-calling, context window)
- Which provider class to use

When a user adds an LLM API key in the UI, the system looks up the model in this registry.

---

## Streaming

Chat models support streaming. The `chat()` method yields token strings. The caller (dialog service or canvas component) collects them and pushes to SSE.

---

## Adding a New Provider

1. Add a subclass in the relevant `rag/llm/*.py` file
2. Implement the interface method(s)
3. Add model entries to `conf/models/`
4. Register the provider name in `rag/llm/__init__.py`

---

## Embedding Dimensions

Different embedding models produce different vector sizes (768, 1024, 1536, 3072...). The index is created with the dimension of the first model used. **Changing embedding models on an existing knowledge base requires re-indexing** — the dimensions won't match.

---

## Things to Read

1. [rag/llm/chat_model.py](../rag/llm/chat_model.py) — start with `GptTurbo` as the canonical implementation
2. [rag/llm/embedding_model.py](../rag/llm/embedding_model.py) — see how `encode()` handles batching
3. [api/db/services/llm_service.py](../api/db/services/llm_service.py) — how user config maps to a class instance
