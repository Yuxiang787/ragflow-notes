# 02 — Document Processing Pipeline

## Overview

Every uploaded file passes through three stages before it can be retrieved:

```
Upload → Parse (deepdoc) → Chunk (rag/flow) → Embed → Index (ES/Infinity)
```

---

## Stage 1: Parsing (`deepdoc/`)

Entry point depends on file format. The parser registry lives in `deepdoc/parser/__init__.py`.

| Format | Parser |
|--------|--------|
| PDF | `deepdoc/parser/pdf_parser.py` (layout + OCR pipeline) |
| DOCX | `deepdoc/parser/docx_parser.py` |
| Excel | `deepdoc/parser/excel_parser.py` |
| PPT | `deepdoc/parser/ppt_parser.py` |
| HTML | `deepdoc/parser/html_parser.py` |
| Markdown | `deepdoc/parser/markdown_parser.py` |
| Plain text | `deepdoc/parser/txt_parser.py` |

**PDF is the most complex**: it uses `deepdoc/vision/` for layout detection (table regions, columns, figures) before extracting text. Layout-aware parsing is what distinguishes RAGFlow from naive PyPDF2 extraction.

### What a parser returns

A list of `(text_chunk, metadata)` tuples where metadata can include:
- Page number, bounding box coordinates
- Whether the chunk is a table, figure caption, or heading
- Confidence scores from OCR

---

## Stage 2: Chunking (`rag/flow/`)

Chunking strategy is configured per-knowledge-base. The strategy name maps to a file in `rag/flow/`:

| Strategy | When to use |
|----------|-------------|
| `naive` | General documents, fixed-size sliding window |
| `paper` | Academic papers (section-aware) |
| `book` | Long books |
| `qa` | Pre-formatted Q&A pairs |
| `table` | Structured tabular data |
| `knowledge_graph` | GraphRAG extraction |

The chunker receives raw parser output and produces the final chunks that will be stored and indexed.

**Where to look**: `rag/flow/` — each strategy is a Python module with a `chunk()` function.

---

## Stage 3: Embedding & Indexing

After chunking, each chunk is:

1. **Embedded** — passed to the configured embedding model (`rag/llm/embedding_model.py`)
2. **Indexed** — written to Elasticsearch or Infinity via `common/doc_store/`

The index entry stores:
- Dense vector (for semantic search)
- Raw text (for BM25 keyword search)
- Metadata (document ID, knowledge base ID, page, position)

---

## Advanced: RAPTOR

RAPTOR (`rag/raptor.py`) adds a summarization layer on top of the base chunks. After chunking, it recursively clusters and summarizes chunks into higher-level "summary chunks", then indexes those too. This lets retrieval work at multiple granularities.

The RAPTOR layer metadata is now persisted to MySQL (see recent commit `f3b7d55`).

---

## Advanced: Metadata Extraction

PDF bookmark outlines are extracted and stored as document metadata (commit `0d87ece`). This is surfaced via `api/db/services/doc_metadata_service.py`.

---

## Key Files to Read (in order)

1. [api/db/services/document_service.py](../api/db/services/document_service.py) — task dispatch
2. [deepdoc/parser/pdf_parser.py](../deepdoc/parser/pdf_parser.py) — most complex parser
3. [rag/flow/](../rag/flow/) — pick one chunking strategy to read in full
4. [common/doc_store/](../common/doc_store/) — index abstraction

---

## Things to Experiment With

- Change the chunking strategy on a knowledge base and re-index to see how chunk boundaries shift.
- Enable `DOC_ENGINE=infinity` to see how the index layer swaps transparently.
- Look at what the `naive` chunker produces vs. `paper` on the same PDF.
