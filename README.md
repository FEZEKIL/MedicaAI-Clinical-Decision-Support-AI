# MedIQ Insights · Phase 1

### Clinical Decision Support AI (Hybrid RAG Prototype)

MedIQ Insights is a **medical document intelligence system** that uses Hybrid Retrieval-Augmented Generation (RAG) to analyze clinical PDFs such as WHO guidelines, CDC reports, hypertension manuals, and cardiology specifications.

It is designed as a **Phase 1 prototype for a hospital-grade Clinical Decision Support System (CDSS)**.

---

## 🧠 Project Overview

MedIQ Insights extracts knowledge from multiple clinical documents and enables natural language medical querying such as:

> “What are the symptoms of hypertensive emergency?”

The system retrieves relevant medical evidence from indexed documents and generates structured answers using an LLM.

---

## ⚙️ Architecture (Phase 1)

### 1. Document Ingestion

* PDFs loaded from IBM Cloud Object Storage (COS)
* Extracted using `PyPDF`

### 2. Chunking Engine

* Sentence-based splitting
* Overlap handling for context preservation

### 3. Embedding Layer

* Model: `all-MiniLM-L6-v2`
* Converts text chunks into 384-dim embeddings

### 4. Vector Search (FAISS)

* Fast semantic similarity search
* L2 distance indexing

### 5. Keyword Search (BM25)

* Sparse retrieval for exact medical terms

### 6. Hybrid Search

* Combines FAISS + BM25 results
* Improves recall and precision

### 7. LLM Reasoning Layer

* IBM watsonx.ai (LLaMA 3.3 70B Instruct)
* Context-grounded medical answering

---

## 📊 Dataset

The system processes **9 medical PDFs**, including:

* WHO clinical guidelines
* CDC reports
* Hypertension clinical manuals
* Cardiology specification documents
* PubMed Central literature

---

## 🚀 Key Features

* Hybrid Retrieval (Semantic + Keyword)
* FAISS vector search (3535+ embeddings)
* BM25 lexical ranking
* Multi-document medical reasoning
* Context-grounded LLM responses
* Zero hallucination prompting strategy

---

## 🧪 Example Query

**Input:**

> What are the symptoms of hypertensive emergency?

**Output includes:**

* Chest pain
* Shortness of breath
* Blurred vision
* Seizures
* Reduced urine output
* Neurological symptoms

---

## 🧰 Tech Stack

* Python 3.10+
* IBM Watsonx.ai (LLM)
* SentenceTransformers
* FAISS
* BM25 (rank-bm25)
* PyPDF
* IBM Cloud Object Storage (COS)

---

## 📦 Installation

```bash
pip install -r requirements.txt
```

---

## ▶️ How to Run

1. Upload PDFs to IBM Cloud Object Storage
2. Run notebook or scripts in `/src`
3. Build embeddings + FAISS index
4. Execute hybrid search
5. Query system via LLM pipeline

---

## 📌 Limitations (Phase 1)

* No reranker yet
* No metadata tagging per chunk
* No multi-agent system
* Notebook-based prototype (not API-ready)

---

## 🧭 Roadmap (Phase 2+)

* Metadata tagging per chunk
* Cross-encoder reranking
* Multi-agent system:

  * Retriever Agent
  * Risk Analysis Agent
  * Compliance Agent
* FastAPI production backend
* Docker deployment

---

## 🏥 Clinical Disclaimer

This system is a **decision-support prototype only** and is not intended for real-world clinical diagnosis or treatment.

---

## 👨‍💻 Author

Built as a portfolio project demonstrating:

* Hybrid RAG systems
* Clinical NLP pipelines
* Enterprise AI architecture design

* Phase 1 Architecture Diagram (Simple View)

            ┌──────────────────────┐
            │  IBM Cloud Storage   │
            │  (9 Medical PDFs)    │
            └─────────┬────────────┘
                      ↓
            ┌──────────────────────┐
            │   PDF Ingestion      │
            │   (PyPDF)            │
            └─────────┬────────────┘
                      ↓
            ┌──────────────────────┐
            │   Chunking Layer     │
            │   (~4513 chunks)     │
            └─────────┬────────────┘
                      ↓
    ┌─────────────────┴─────────────────┐
    ↓                                   ↓

┌──────────────────┐ ┌──────────────────┐
│ FAISS Index │ │ BM25 Index │
│ (Semantic Search)│ │ (Keyword Search) │
└─────────┬────────┘ └─────────┬────────┘
↓ ↓
└───────────┬──────────────────────┘
↓
┌──────────────────────────┐
│ Hybrid Retrieval Layer │
│ (Merge + Deduplicate) │
└──────────┬───────────────┘
↓
┌──────────────────────────┐
│ watsonx.ai LLM (LLaMA) │
│ Context-grounded answer │
└──────────┬───────────────┘
↓
┌──────────────────────────┐
│ Final Medical Answer │
└──────────────────────────┘

---
