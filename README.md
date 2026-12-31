# Advanced RAG Experiments with LangGraph

This repository is a Python and Streamlit project for experimenting with retrieval-augmented generation over a small local document collection. It combines dense retrieval, BM25 keyword search, rank fusion, reranking and several query/answer evaluation patterns.

## Main components

- `src/ingestion/` — document loading and parent/child chunking.
- `src/retrieval/hybrid.py` — sentence-transformer embeddings, BM25 search and reciprocal-rank fusion.
- `src/ranking/` — cross-encoder reranking.
- `src/transformation/` — query transformation and HyDE-style retrieval.
- `src/agents/` — CRAG-style relevance checks, Self-RAG evaluation and Text-to-SQL helpers.
- `src/guardrails/` — input/output validation rules.
- `src/cache/` — SQLite cache using query embeddings.
- `src/graph/` — orchestration with LangGraph and a local fallback state-machine implementation.
- `data/sample_corpus/` — small HR, architecture and cloud-security sample documents.
- `notebooks/` — eight notebooks covering the individual techniques.
- `app.py` — Streamlit interface.
- `scripts/test_integration.py` — integration tests for selected components.

## Run locally

Use Python 3.10 or later. Create a virtual environment and install the packages:

```bash
python -m venv .venv
# Activate the environment, then:
pip install -r requirements.txt
streamlit run app.py
```

The first retrieval run may download the sentence-transformer model. Set any required provider or search API keys in a local `.env` file; do not commit credentials.

Run the included tests with:

```bash
python -m unittest scripts.test_integration
```

## Scope and limitations

The project demonstrates several RAG techniques on a small local corpus. It is not an enterprise deployment or a validated production search service. The guardrails are rule-based, retrieval quality depends on the chosen documents and embedding model, and the evaluation agents do not provide a formal guarantee against hallucinations.

The dashboard can show retrieved context and metadata, but those are not a substitute for human verification of source passages. Add authentication, access controls, document-level permissions, monitoring and a documented evaluation set before considering use with private or sensitive data.
