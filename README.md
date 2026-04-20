# Vector Database & Knowledge Graph

A step-by-step Jupyter notebook comparing how **Vector Databases** and **Knowledge Graphs** work, using the same source document.

## What You'll Learn

1. How text is chunked into pieces
2. How chunks become numerical vectors (embeddings)
3. How vectors are stored and queried in a vector DB (ChromaDB)
4. How entities and relationships are extracted to build a knowledge graph (spaCy + NetworkX)
5. How queries differ between the two systems
6. When to use which approach

## Setup

```bash
python -m venv venv
source venv/bin/activate
pip install chromadb sentence-transformers networkx matplotlib spacy numpy scikit-learn
python -m spacy download en_core_web_sm
```

## Run

```bash
source venv/bin/activate
jupyter notebook vector_db_and_knowledge_graph.ipynb
```

## Dependencies

- **chromadb** — embedded vector database
- **sentence-transformers** — text embeddings (all-MiniLM-L6-v2)
- **networkx** — graph data structure
- **matplotlib** — visualizations
- **spaCy** — named entity recognition
- **scikit-learn** — PCA for dimensionality reduction
