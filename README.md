# Semantic VectorDB
### High-Performance Vector Database with Local RAG Pipeline in C++

Semantic VectorDB is a C++ implementation of a Vector Database that demonstrates how modern AI retrieval systems work internally. The project implements multiple nearest-neighbor search algorithms, supports semantic search using vector embeddings, and integrates a local Retrieval-Augmented Generation (RAG) pipeline powered by Ollama.

The application provides an interactive web interface to compare search algorithms, visualize vector relationships, store embedded documents, and query them using a local Large Language Model.

---

## Features

### Vector Search Algorithms
- Hierarchical Navigable Small World (HNSW)
- KD-Tree
- Brute Force Search

### Distance Metrics
- Cosine Similarity
- Euclidean Distance
- Manhattan Distance

### Semantic Search
- 16-dimensional demo vectors
- Real 768-dimensional document embeddings
- Top-K nearest neighbour retrieval

### Retrieval-Augmented Generation (RAG)
- Local embedding generation using **nomic-embed-text**
- Local LLM inference using **llama3.2:1b**
- Context retrieval through HNSW
- AI-powered question answering over uploaded documents

### Visualization
- Interactive 2D PCA Scatter Plot
- HNSW Graph Visualization
- Live Search Results
- Algorithm Benchmark Comparison

### REST API
- Insert vectors
- Delete vectors
- Search vectors
- Benchmark search algorithms
- Upload documents
- Query AI assistant
- Database statistics

---

# System Architecture

```

                    User
                      │
                      ▼
               Web Interface
                      │
                HTTP REST API
                      │
                      ▼
               C++ Backend Server
                      │
      ┌───────────────┼───────────────┐
      │               │               │
      ▼               ▼               ▼
  Brute Force      KD-Tree          HNSW
      │
      ▼
 Vector Database
      │
      ▼
 Ollama Embedding Model
 (nomic-embed-text)
      │
      ▼
 Document Embeddings (768D)
      │
      ▼
 Ollama LLM (llama3.2:1b)
      │
      ▼
 AI Response
