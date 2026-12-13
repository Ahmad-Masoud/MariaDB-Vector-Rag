# MariaDB Vector Search and RAG

A local retrieval-augmented question-answering application built with MariaDB 11.8, sentence-transformer embeddings, and Ollama. It indexes a curated collection of English Wikipedia articles, retrieves relevant passages using MariaDB's native vector type and cosine distance, and generates answers grounded in those passages.

## Features

- Native `VECTOR(384)` storage and an HNSW cosine-distance index in MariaDB.
- Wikipedia ingestion with section-aware chunking, deduplication, and incremental updates.
- Semantic retrieval with optional category, article-length, and ingestion-date filters.
- Local answer generation using Ollama (`llama3.2:3b` by default).
- Streamlit interface with ranked passages, similarity scores, and Wikipedia source links.
- Evaluation scripts reporting retrieval, citation, answer-key coverage, and latency metrics.

## Architecture

```text
Question -> Sentence Transformer -> MariaDB vector search -> ranked passages
        -> Ollama answer generation -> Streamlit answer with linked sources
```

The relational metadata and embeddings are kept together in MariaDB. A single SQL query calculates cosine distance, joins chunks to article metadata, and applies the supported filters. Article link relationships are not indexed.

## Requirements

- Python 3.11
- Docker with Docker Compose
- MariaDB 11.8 (provided by Docker Compose)
- Ollama and the `llama3.2:3b` model

## Setup

1. Clone the repository and enter it:

   ```bash
   git clone https://github.com/Ahmad-Masoud/MariaDB-Vector-Rag.git
   cd MariaDB-Vector-Rag
   ```

2. Create and activate a virtual environment, then install dependencies:

   ```bash
   python -m venv .venv
   # macOS/Linux
   source .venv/bin/activate
   # Windows PowerShell: .venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   ```

3. Configure the database environment and start MariaDB:

   ```bash
   cp .env.example .env
   docker compose up -d
   docker compose ps
   ```

   On PowerShell, use `Copy-Item .env.example .env` instead of `cp`. Edit `.env` if you need different database credentials. The SQL initialization scripts run when Docker creates the database volume for the first time.

4. Install and start [Ollama](https://ollama.com), then fetch the configured model:

   ```bash
   ollama pull llama3.2:3b
   ```

5. Ingest the curated Wikipedia corpus:

   ```bash
   python -m src.ingest
   ```

6. Launch the application:

   ```bash
   streamlit run app.py
   ```

Open the local URL printed by Streamlit. On first use, the sentence-transformer model is downloaded by its library if it is not already available locally.

## Ingestion commands

The curated corpus and categories are defined in [`data/corpus.json`](data/corpus.json). Ingestion is incremental and can be safely rerun.

```bash
python -m src.ingest --only-category databases
python -m src.ingest --titles "Vector database" --category databases
python -m src.ingest --from-category "Information retrieval" --limit 25 --category information-retrieval
python -m src.ingest --dry-run --export chunks.jsonl
python -m src.ingest --force
python -m src.ingest --prune
```

Wikipedia requests use a descriptive User-Agent and configurable delay. Set `WIKI_CONTACT` in `.env` to an email address or project URL. Chunk size, overlap, embedding model, and database connection settings are also configurable there; see [`.env.example`](.env.example).

## Evaluation and benchmark

Run the end-to-end evaluation against `data/evaluation.json`:

```bash
python evaluate.py
```

This writes `evaluation-results.json` and `evaluation-results.csv`. To isolate retrieval or select a different output path:

```bash
python evaluate.py --retrieval-only
python evaluate.py --k 10 --output reports/run-1
```

`benchmark.py` compares indexed vector retrieval with a forced full table scan:

```bash
python benchmark.py
```

The checked-in evaluation results are an example run, not a hardware-independent performance guarantee. Dataset size, database state, model warm-up, and local hardware affect timings. Evaluation labels and automatic key-point/citation checks should be reviewed; they are not a substitute for human assessment of factual support.

## Project layout

```text
app.py                  Streamlit application
benchmark.py            HNSW versus full-scan timing script
evaluate.py             Evaluation command-line entry point
src/                    Ingestion, chunking, embeddings, search, generation
sql/                    MariaDB schema and ingestion metadata migration
data/                   Curated Wikipedia corpus and evaluation questions
docs/                   Dataset selection notes
tests/                  Unit tests
docker-compose.yml      MariaDB 11.8 service
```

## License

The project code is licensed under the MIT License; see [LICENSE](LICENSE). Wikipedia content is licensed under CC BY-SA 4.0. The ingestion and UI retain article titles and links for attribution.
