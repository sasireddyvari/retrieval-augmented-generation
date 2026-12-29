# Retrieval-Augmented Generation

Notebook implementations covering embedding retrieval, query expansion, cross-encoder reranking and retrieval failure cases.

## Implemented capabilities

- Developed embedding-based retrieval and query expansion workflows.
- Implemented cross-encoder reranking and analyzed vector search failure cases.

## Architecture / workflow

```mermaid
flowchart LR
    A[Query] --> B[Query expansion]
    B --> C[Embedding retrieval]
    C --> D[Candidate passages]
    D --> E[Cross-encoder reranking]
    E --> F[Ranked evidence]
```

Combined workflow of the individual retrieval notebooks.

## Advantages and trade-offs

Reranking can improve ordering at additional inference cost. Expansion may improve recall but can introduce irrelevant terms. Evaluate retrieval quality before adding response generation.

## Repository structure

| Notebook | Topic |
| --- | --- |
| `Embeddings_Based_Retrieval.ipynb` | Embedding-based retrieval |
| `Query_Expansion.ipynb` | Query expansion |
| `Cross_Encoder_Reranking.ipynb` | Cross-encoder reranking |
| `Vector_Search_Fails.ipynb` | Vector search failure cases |

Retrieval is evaluated separately from response generation.

## Embedding retrieval

BERT vs. sentence-transformer retrieval:

![image](https://github.com/sasireddyvari/Retrieval-Augmented-Generation-RAG/assets/48015531/57aaf782-bbee-4abe-bb8f-c2792b9ce208)

## Installation and usage

Open notebooks in Jupyter and install their model-specific dependencies as needed.
