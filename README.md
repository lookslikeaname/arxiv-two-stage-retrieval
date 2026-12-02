# arxiv-two-stage-retrieval
Semantic Search for Scientific Papers (arXiv)

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-2.1-orange)
![Status](https://img.shields.io/badge/Status-Educational_Project-green)

This project implements a semantic search engine that retrieves relevant scientific papers for natural language queries.
The system uses a Two-Stage Retrieval pipeline and reaches **MRR@5 = 0.938** on 1,000 test queries with ~150 ms latency per query.

## Project Overview

The goal of this project was to build a search system that indexes scientific articles from arXiv and matches them with user queries.
Unlike keyword-based search (e.g., BM25), this system uses dense vector embeddings to match queries and papers by meaning, and then refines the ranking with a cross-encoder.

## Key Features
- **Semantic Understanding:** Matches queries to documents based on meaning, not just keyword overlap.
- **Two-Stage Pipeline:** Combines fast retrieval with precise re-ranking.
- **Evaluation:** MRR@5 on a test set of 1,000 queries.
- **Performance Profiling:** Latency analysis of each stage of the pipeline.

## Tech Stack
- Python 3.10+
- LangChain: document loading and vector store integration.
- FAISS: similarity search and vector indexing.
- Sentence-Transformers: bi-encoder and cross-encoder models.
- Pandas / NumPy / Matplotlib: data handling, metrics and plots.

## Data
- **Corpus:** 98,213 arXiv papers. Each paper is indexed as one document: `title + ". " + abstract`. The other metadata fields (id, authors, journal reference, etc.) are kept as document metadata.
- **Test set:** 1,000 natural language queries, each paired with the id of the one paper that answers it.

The data files (`arxiv-metadata-s.json`, `test_sample.csv`) are not included in the repository because of their size.

## Architecture & Pipeline
The search pipeline consists of two stages:
1. **Retrieval (Candidate Generation)**
   - Model: `BAAI/bge-large-en-v1.5` (Bi-Encoder), normalized embeddings.
   - Index: FAISS (FlatL2, exact search).
   - Process: The query is converted into a vector, and the top-20 most similar papers are retrieved from the index.
   - Role: Fast filtering of the whole corpus.
2. **Re-ranking (Precision Refinement)**
   - Model: `cross-encoder/ms-marco-MiniLM-L-6-v2`.
   - Process: The cross-encoder scores each (query, paper) pair from the top-20 candidates. The candidates are re-sorted, and the top-5 are returned.
   - Role: More precise ranking, since the model reads the query and the paper together.

## Performance & Results

The system was evaluated on 1,000 test queries with MRR@5: the score for a query is 1/rank of the correct paper in the top-5, or 0 if it is not there.

| System | MRR@5 | Latency per query |
| :--- | :--- | :--- |
| Dense retrieval (top-20) + cross-encoder re-ranking (top-5) | **0.938** | ~150 ms |

<img width="572" height="121" alt="image" src="https://github.com/user-attachments/assets/4355c6c2-d05e-461c-b827-c28e68978a40" />
<img width="796" height="494" alt="image" src="https://github.com/user-attachments/assets/b2e0931b-e217-4369-9d56-22d94baaf331" />

## Latency Profiling

I measured the time distribution for a single query (Colab GPU):
- Retrieval Phase: ~39% (58 ms)
- Re-ranking Phase: ~61% (92 ms)

The re-ranking step takes most of the time, which is the cost of reading every query-paper pair with a cross-encoder.
<img width="764" height="383" alt="image" src="https://github.com/user-attachments/assets/d2e20fdb-4f33-4eef-a0d9-748bac55c118" />

## Next Steps
- Run the dense-only baseline (`evaluate_and_profile` in the notebook) to measure how much the re-ranking stage adds to MRR@5.
- Try a larger number of candidates for re-ranking (e.g., top-50) and compare quality and latency.
