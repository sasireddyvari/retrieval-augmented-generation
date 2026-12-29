# Retrieval-Augmented Generation

Notebook experiments covering embedding retrieval, query expansion, cross-encoder reranking and retrieval failure cases.

**Status:** Research notebooks.

## Problem and approach

Similarity alone may miss relevant evidence. The experiments separate retrieval, query expansion and reranking to explore where each technique helps.

## Architecture / workflow

```mermaid
flowchart LR
    A[Query] --> B[Query expansion]
    B --> C[Embedding retrieval]
    C --> D[Candidate passages]
    D --> E[Cross-encoder reranking]
    E --> F[Ranked evidence]
```

Conceptual workflow across the notebooks; not a single integrated application.

## Advantages and trade-offs

Reranking can improve ordering at additional inference cost. Expansion may improve recall but can introduce irrelevant terms. Evaluate retrieval quality before adding response generation.

## Repository structure

| Notebook | Topic |
| --- | --- |
| `Embeddings_Based_Retrieval.ipynb` | Embedding-based retrieval |
| `Query_Expansion.ipynb` | Query expansion |
| `Cross_Encoder_Reranking.ipynb` | Cross-encoder reranking |
| `Vector_Search_Fails.ipynb` | Vector search failure cases |

The notebooks explore retrieval techniques independently of response generation. Model-specific dependencies and setup are provided in the notebooks where available.

## Embedding retrieval

BERT vs. sentence-transformer retrieval:

![image](https://github.com/sasireddyvari/Retrieval-Augmented-Generation-RAG/assets/48015531/57aaf782-bbee-4abe-bb8f-c2792b9ce208)

## Installation and usage

Open notebooks in Jupyter and install their model-specific dependencies as needed.

## Testing and benchmarks

The notebooks provide individual retrieval experiments; no unified automated benchmark or reproduced performance claim is established.

## Limitations

No end-to-end production RAG service is included.

## License

No explicit license file is present.
