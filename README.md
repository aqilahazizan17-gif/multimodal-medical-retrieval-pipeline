# Multimodal Medical Retrieval Pipeline

![Status](https://img.shields.io/badge/Status-In%20Progress-orange)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)

## Project Overview

An undergraduate research project focused on the development and performance evaluation of a multimodal Python ELT pipeline for contextual medical retrieval using BiomedCLIP, vector search algorithms, and MongoDB Atlas.

The project investigates the computational efficiency, retrieval performance, and scalability of exact and approximate nearest-neighbour search (ANN) implementations for medical text and image retrieval.

## Key Achievements

1. Processed 91,685 medical text and image records for multimodal retrieval.
2. Generated 183,370 biomedical embeddings, each containing 512 dimensions using BiomedCLIP.
3. Implemented 5 vector search approaches: exact k-NN, FAISS FLAT, FAISS IVF, FAISS HNSW, MongoDB Atlas-based HNSW
4. Applied L2 normalisation and cosine similarity for consistent vector retrieval.
5. Conducted quantitative performance benchmarking using 1,000 query embeddings.
6. Evaluated index construction time, search latency, throughput, Recall@5, index size, and scalability.
7. Analysed individual-query latency distributions using P50, P95, and P99 percentiles.
8. Developed scientific visualisations for comparative computational performance analysis.

## Technical Stack

| Category | Technologies |
|---|---|
| Programming | Python |
| Deep Learning | PyTorch, BiomedCLIP |
| Data Processing | NumPy, Pandas, Regex, Pillow |
| Vector Search | Scikit-learn, FAISS |
| Database | MongoDB Atlas, PyMongo |
| Visualisation | Matplotlib |
| Development | Google Colab |

## System Architecture

```text
Medical Dataset
      |
Data Extraction and Preparation
      |
BiomedCLIP Multimodal Vectorisation
      |
512-Dimensional Text and Image Embeddings
      |
L2 Normalisation
      |
Vector Search and Performance Evaluation
      |
MongoDB Atlas Integration (In Progress)
      |
Contextual Medical Retrieval
```

## Search Implementations

| Method | Search Strategy |
|---|---|
| k-NN (Exact Baseline) | Exhaustive nearest-neighbour search |
| FAISS Flat | Exact similarity search |
| FAISS IVF | Cluster-based approximate search |
| FAISS HNSW | Graph-based approximate search |
| MongoDB Atlas Vector Search | Database-native vector retrieval (in progress) |

## Performance Evaluation

The retrieval implementations are evaluated using:

- Index construction time
- Search latency
- P50, P95, and P99 latency
- Query throughput (QPS)
- Recall@5 against exact k-NN
- Index and data size
- Scalability across different gallery sizes

Recall@5 measures agreement with the exact nearest-neighbour reference rather than clinical diagnostic accuracy.

## Dataset and Privacy

This project utilises MIMIC-CXR-derived medical text and image data.

The original medical dataset, patient-related information, generated medical embeddings, and database credentials are not included in this repository due to privacy, security, and data-access restrictions.

## Current Development Status

- [x] Medical data preprocessing
- [x] Multimodal biomedical vectorisation
- [x] Exact and approximate vector search implementations
- [x] Quantitative batch benchmarking
- [x] Individual-query latency analysis
- [x] Performance visualisation
- [x] Initial scalability experiments
- [ ] Final validation of scalability recall measurements
- [ ] MongoDB Atlas Vector Search integration
- [ ] Database-native performance benchmarking
- [ ] End-to-end multimodal retrieval prototype

## Academic Background

Final Year Project (FYP)

Bachelor of Science in Physics (Honours)

Specialisation in Computational Physics

International Islamic University Malaysia (IIUM)

## Disclaimer

This project is intended for academic research and computational performance evaluation. It is not a clinical diagnostic tool.
