# FilingQuery

SEC Filing Intelligence Platform for asking natural language questions over SEC filings such as 10-K, 10-Q, and 8-K documents.

## Overview

FilingQuery is a production-style RAG system built for financial document search and question answering. It lets users ask questions in plain English and returns answers grounded in SEC filings with source citations.

The core idea is hybrid retrieval:
- BM25 handles exact keyword matches such as ticker symbols, clauses, and filing terms
- pgvector handles semantic similarity across filing text
- A reranker improves final context quality before answer generation

This project is built to show:
- Real-world document ingestion
- Hybrid retrieval design
- Citation-enforced answering
- Evaluation-driven iteration

## Why this project

Financial filings are large, dense, and hard to search manually. FilingQuery reduces research time by turning thousands of filings into a searchable question-answering system.

This project is useful because it demonstrates:
- RAG architecture beyond a simple vector search demo
- Structured document ingestion and indexing
- Retrieval optimization with reranking
- Evaluation-backed improvements instead of guessed quality claims

## Features

- Ingests SEC filings from EDGAR
- Chunks filings with metadata such as ticker, form type, year, and section
- Uses hybrid retrieval with BM25 + pgvector
- Supports semantic search with sentence-transformer embeddings
- Uses a CrossEncoder reranker for better top results
- Enforces citations in generated answers
- Exposes a FastAPI endpoint for querying
- Runs in Docker for local development

## Architecture

```text
SEC EDGAR API
     │
     ▼
[Ingestion Pipeline]
  ├── Download filings
  ├── Section-aware chunking
  └── Metadata enrichment
     │
     ▼
[Dual Index]
  ├── BM25 Index
  └── pgvector Index
     │
     ▼
[Ensemble Retriever]
     │
     ▼
[CrossEncoder Reranker]
     │
     ▼
[Citation-Enforced Answer Chain]
     │
     ▼
[FastAPI API]
  POST /query
```

## Tech Stack

- Python
- LangChain
- rank_bm25
- PostgreSQL
- pgvector
- sentence-transformers
- CrossEncoder reranker
- GPT-4o-mini via OpenAI API
- FastAPI
- Uvicorn
- Docker
- docker-compose
- sec-edgar-downloader

## Project Structure

```text
filingquery/
├── README.md
├── data/
│   └── ingest.py
├── indexing/
│   ├── bm25_index.py
│   └── pgvector_index.py
├── retrieval/
│   ├── ensemble.py
│   └── reranker.py
├── finetuning/
│   ├── train.py
│   └── evaluate.py
├── api/
│   └── main.py
├── results/
│   ├── baseline_ndcg.json
│   ├── finetuned_ndcg.json
│   ├── baseline_eval.json
│   └── final_eval.json
├── Dockerfile
├── docker-compose.yml
└── requirements.txt
```

## API

### Query filings

`POST /query`

Request:
```json
{
  "question": "What risk factors did Apple mention in its 2023 10-K?"
}
```

Response:
```json
{
  "answer": "Answer with citations...",
  "sources": ["AAPL 10-K 2023, Risk Factors"],
  "latency_ms": 123.45
}
```

## Getting Started

### Prerequisites

- Python 3.11
- Docker and Docker Compose
- OpenAI API key
- PostgreSQL with pgvector

### Local setup

```bash
git clone https://github.com/your-username/filingquery.git
cd filingquery
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### Run with Docker

```bash
docker-compose up --build
```

### Run locally

```bash
uvicorn api.main:app --host 0.0.0.0 --port 8000
```

## Evaluation

This project is designed to be evaluated with EvalTrace.

Tracked goals include:
- Answer relevance on 500+ evaluation queries
- Retrieval precision improvement after embedding fine-tuning
- Sub-150ms retrieval latency target
- 5K+ filing chunks indexed

## Roadmap

- [ ] Complete SEC ingestion pipeline
- [ ] Build BM25 + pgvector hybrid retrieval
- [ ] Add CrossEncoder reranker
- [ ] Enforce citations in every answer
- [ ] Fine-tune embedding model on financial text
- [ ] Measure NDCG@10 before and after fine-tuning
- [ ] Run EvalTrace benchmark suite
- [ ] Publish real metrics in `results/`

## Demo

TODO:
- Add architecture diagram
- Add API demo GIF or screenshots
- Add sample queries and outputs
- Add final metrics table after measurement

## Related Projects

- EvalTrace — evaluation harness for FilingQuery
- ReviewBot — multi-agent code review system

## License

MIT
