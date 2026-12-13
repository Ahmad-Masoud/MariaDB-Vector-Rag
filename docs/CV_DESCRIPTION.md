# CV description

## Project entry

**MariaDB Vector Search and Retrieval-Augmented Generation** | Python, MariaDB 11.8, Streamlit, Ollama

- Built a local RAG application that ingests and chunks Wikipedia articles, then generates 384-dimensional sentence embeddings for semantic retrieval.
- Implemented MariaDB native vector search with an HNSW cosine-distance index and SQL filters for article category, length, and ingestion date.
- Developed a Streamlit interface that generates answers with a local Ollama model and displays ranked passages with source links.
- Created repeatable ingestion, benchmarking, and evaluation workflows to measure retrieval quality, citations, and latency.

## Optional quantified bullet

- On the checked-in 14-question evaluation run, retrieval achieved 0.89 Recall@5 and 0.96 MRR@5, with 110 ms average retrieval latency. Results are specific to the included dataset and run environment.
