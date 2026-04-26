# Precise RAG for Legal Domains

A step-by-step notebook that walks through a practical RAG system built for legal texts, regulations, compliance manuals, and any document where precision matters.

## What it covers

The notebook builds a full retrieval pipeline from scratch, explaining the reasoning behind each decision:

- **Parent-child chunking**: index small pieces for accurate search, but retrieve large pieces so the LLM has enough context for complete answers
- **Hybrid search**: combine vector similarity and keyword matching so exact terms like regulation codes, acronyms, and article numbers are never missed
- **LLM reranking**: after retrieval, ask the model to score each candidate by how well it actually answers the question, not just by topic similarity

Each step prints its intermediate output so you can see what the pipeline is doing, not just what it returns at the end.

## Requirements

You need Ollama running locally with two models:

```bash
ollama pull nomic-embed-text
ollama pull gemma4
```

Then install the Python packages:

```bash
pip install ollama faiss-cpu rank-bm25 numpy matplotlib
```

## How to run it

Open `rag_prototype_demo.ipynb` and run the cells from top to bottom. The notebook is self-contained: a synthetic regulation document is included as the corpus, so you do not need to bring your own file to get started.

## What you will see at each step

**Chunking:** prints the parent/child hierarchy and size statistics so you can see how the document was split.

**Indexing:** times the embedding process and confirms the FAISS and BM25 indexes are ready.

**Hybrid search:** prints a score table showing FAISS and BM25 scores side by side, and the combined score that results from blending them.

**Reranking:** shows each chunk's score before and after the LLM evaluation. You can see which chunks moved up, which moved down, and which were dropped by the quality gate.

**Context assembly:** prints which parent chunks were selected and how many characters they contain.

**Generation:** prints the final answer for each demo query.

**Chart:** generates a scatter plot showing the score shift from hybrid search to LLM reranking for one example query.

## Configuration

All key parameters are at the top of the notebook in one place:

| Parameter | Default | What it controls |
|-----------|---------|-----------------|
| `CHILD_SIZE` | 500 chars | How small the search chunks are |
| `PARENT_SIZE` | 2000 chars | How large the generation context is |
| `ALPHA` | 0.8 | Balance between semantic and keyword search |
| `TOP_K` | 10 | How many candidates to retrieve before reranking |
| `THRESHOLD` | 0.2 | Minimum score to keep a chunk in the final context |

## Using your own document

Replace the `RAW_TEXT` string in Step 1 with text from your document.

For PDF files:

```python
import fitz
doc = fitz.open('your_document.pdf')
RAW_TEXT = '\n'.join(page.get_text() for page in doc)
```

For Word files:

```python
import docx
doc = docx.Document('your_document.docx')
RAW_TEXT = '\n'.join(p.text for p in doc.paragraphs)
```

## Extending the prototype

The pipeline is built in independent layers that you can swap or scale without changing the others:

- **Storage**: replace the in-memory FAISS index with Qdrant, ChromaDB, or pgvector for persistence across sessions
- **Multiple documents**: merge FAISS indexes, combine BM25 corpora, and track a `doc_id` field in chunk metadata to know where each result came from
- **Speed**: parallelize the LLM reranking calls with `asyncio.gather` to process all candidates at once instead of one by one
- **Cloud models**: swap `GEN_MODEL` for Claude or GPT-4 by replacing the `ollama.chat` call with the corresponding SDK
