# 🧠 Enterprise AI Knowledge & Assistance Platform

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/RAG-Retrieval%20Augmented%20Generation-8A2BE2?style=for-the-badge" alt="RAG"/>
  <img src="https://img.shields.io/badge/LLM-Ollama-black?style=for-the-badge&logo=ollama&logoColor=white" alt="Ollama"/>
  <img src="https://img.shields.io/badge/Sentence--Transformers-Embeddings-orange?style=for-the-badge" alt="Sentence Transformers"/>
</p>

<p align="center">
  <b>Building intelligent knowledge systems through semantic search, hybrid retrieval, neural reranking, and context-aware AI generation.</b>
</p>

<p align="center">
  <a href="#-overview">Overview</a> •
  <a href="#-architecture">Architecture</a> •
  <a href="#-key-features">Features</a> •
  <a href="#-installation">Installation</a> •
  <a href="#-evaluation">Evaluation</a>
</p>

---

## 🚀 Overview

**Enterprise AI Knowledge & Assistance Platform** is a hands-on implementation of an advanced Retrieval-Augmented Generation (RAG) pipeline designed to explore how enterprise knowledge systems retrieve relevant information and generate context-aware responses.

The project uses a simulated grocery delivery company, **Zappy**, as its knowledge domain. It contains policies, customer support playbooks, operational documents, and escalation procedures.

The objective is to progressively improve a baseline RAG system by introducing better document chunking, hybrid retrieval, neural reranking, and metadata-aware access control.

Rather than treating RAG as a simple document-question-answering workflow, this project focuses on understanding retrieval quality, relevance ranking, evaluation, and information access boundaries.

## 🎯 Key Features

| Feature | Description |
|---|---|
| 📄 Document Ingestion | Load and process structured Markdown knowledge documents. |
| 🧩 Intelligent Chunking | Compare fixed-size and structure-aware document chunking. |
| 🧠 Semantic Embeddings | Generate dense vector representations using BGE embeddings. |
| 🔎 Dense Retrieval | Retrieve semantically relevant document chunks using cosine similarity. |
| 🔤 BM25 Retrieval | Implement keyword-based retrieval for exact terms and identifiers. |
| 🔀 Hybrid Search | Combine dense and sparse retrieval using Reciprocal Rank Fusion (RRF). |
| 🎯 Neural Reranking | Improve candidate relevance using a CrossEncoder reranker. |
| 🔐 Metadata Filtering | Filter outdated documents and restrict retrieval according to user roles. |
| 🤖 LLM Integration | Generate context-aware responses using an LLM backend. |
| 📊 RAG Evaluation | Evaluate retrieval quality, answer accuracy, MRR, and prompt token usage. |

## 🏗️ Architecture

The project progressively evolves through five RAG implementations.

```mermaid
flowchart TD
    A["📄 Knowledge Documents"] --> B["Document Ingestion"]
    B --> C["Metadata Extraction"]
    C --> D["Document Chunking"]
    D --> E["Embedding Generation"]
    E --> F["Dense Vector Retrieval"]
    F --> G["Hybrid Retrieval"]
    G --> H["CrossEncoder Reranking"]
    H --> I["Metadata & Access Filtering"]
    I --> J["Context Construction"]
    J --> K["LLM Generation"]
    K --> L["💬 Context-Aware Response"]
    L --> M["📊 Evaluation & Analysis"]
```

### 🔬 Progressive RAG Evolution

| Version | Approach | Improvement |
|---|---|---|
| V0 | Fixed-size chunking + dense retrieval | Baseline RAG implementation |
| V1 | Structure-aware chunking | Preserves document headings and sections |
| V2 | Hybrid retrieval (BM25 + dense search) | Improves semantic and exact-keyword retrieval |
| V3 | CrossEncoder reranking | Improves relevance ordering of retrieved candidates |
| V4 | Metadata-aware retrieval | Handles document freshness and role-based access filtering |

## 🧰 Technology Stack

| Category | Technologies |
|---|---|
| Language | Python |
| Deep Learning | PyTorch |
| Embeddings | Sentence Transformers, BAAI/bge-small-en-v1.5 |
| Reranking | BAAI/bge-reranker-base |
| Retrieval | Dense Vector Search, BM25 |
| Ranking Fusion | Reciprocal Rank Fusion (RRF) |
| LLM Integration | OpenAI-compatible API, Ollama |
| Data Processing | NumPy, Pandas |
| Visualization | Matplotlib |
| Development | VS Code, Jupyter Notebook, Conda |

## 📂 Project Structure

```text
enterprise-ai-knowledge-assistant/
│
├── main.ipynb
├── requirements.txt
├── README.md
├── .gitignore
│
└── rag_system/
    │
    ├── docs/
    │   ├── customer-policies/
    │   ├── agent-playbooks/
    │   ├── escalation-only/
    │   └── ops/
    │
    ├── chunks/
    │   ├── v0_fixed_size/
    │   ├── v1_structured/
    │   └── ...
    │
    └── results/
        └── scoreboard.csv
```

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/sajal327/enterprise-ai-knowledge-assistant.git

cd enterprise-ai-knowledge-assistant
```

### 2. Create a Conda environment

```bash
conda create -n rag-system python=3.11 -y

conda activate rag-system
```

### 3. Install dependencies

```bash
pip install --upgrade pip

pip install -r requirements.txt
```

### 4. Install VS Code extensions

Install the following extensions:

- Python (Microsoft)
- Jupyter (Microsoft)

### 5. Configure the LLM

This project can be configured to use a compatible LLM provider.

For local inference, install [Ollama](https://ollama.com/).

Download the model:

```bash
ollama pull qwen2.5:3b
```

Start the Ollama service and verify that the model responds:

```bash
ollama run qwen2.5:3b
```

Configure the notebook's LLM integration to use the local Ollama endpoint:

```text
http://localhost:11434
```

The notebook's LLM adapter must use an API method supported by your installed Ollama version.

For cloud-based providers, configure the corresponding API credentials through environment variables. Never commit API keys to GitHub.

### 6. Run the notebook

Open the notebook in VS Code:

```bash
code enterprise_ai_knowledge_assistance_platform.ipynb
```

Select the `rag-system` Conda kernel and execute the notebook sequentially.

**Note:** Run each section in order because later experiments depend on objects created by earlier cells.

## 📊 Evaluation

The project uses a fixed golden evaluation dataset containing 12 questions to compare the five RAG versions.

The evaluation examines:

- **Answer Accuracy:** Whether generated answers are correct.
- **Retrieval Accuracy:** Whether the required evidence is retrieved.
- **MRR (Mean Reciprocal Rank):** How highly relevant evidence is ranked.
- **Prompt Token Usage:** Approximate context size and generation cost.

The final evaluation produces a comparative scoreboard across all five implementations.

Results are saved under:

```text
rag_system/results/scoreboard.csv
```

## 🔐 Enterprise Knowledge Access

The final implementation explores metadata-aware retrieval through two important scenarios:

**1. Document Freshness**

When multiple versions of a policy exist, the retrieval pipeline filters out outdated versions using effective-date metadata.

**2. Role-Based Document Access**

Different users have different knowledge access permissions:

- L1 Support Agents
- Escalation Handlers

Documents restricted to escalation handlers are excluded from retrieval for L1 agents.

This demonstrates why access control should be enforced during retrieval rather than relying exclusively on LLM prompt instructions.

*This is an educational retrieval-level access-control implementation, not a complete production authorization or security system.*

## 🧪 Learning Outcomes

By exploring this project, you will understand:

- How document ingestion and chunking affect retrieval quality.
- How dense embeddings represent semantic relationships.
- Why vector search can fail with exact identifiers.
- How BM25 complements semantic retrieval.
- How Reciprocal Rank Fusion combines multiple retrieval strategies.
- Why CrossEncoder reranking improves candidate selection.
- How metadata filtering handles document freshness and access boundaries.
- How to evaluate RAG systems using retrieval and generation metrics.

## 🛣️ Future Improvements

- [ ] Persistent vector database integration (FAISS / Qdrant).
- [ ] Production-ready hybrid retrieval.
- [ ] Query rewriting and expansion.
- [ ] Multi-query retrieval.
- [ ] Advanced RAG evaluation with RAGAS.
- [ ] Hallucination detection and groundedness evaluation.
- [ ] FastAPI-based backend service.
- [ ] Streamlit or React-based user interface.
- [ ] Distributed ingestion and asynchronous processing.
- [ ] Observability, tracing, and performance monitoring.

## 🤝 Contributing

Contributions, suggestions, and discussions are welcome!

1. Fork the repository.
2. Create a feature branch.
3. Implement your changes.
4. Submit a pull request.

If you find this project useful, consider giving it a ⭐ on GitHub!

## 👨‍💻 Author

**Sajal Laha**

Backend Engineer | AI Engineer | Distributed Systems

- GitHub: [@sajal327](https://github.com/sajal327)
- LinkedIn: [Connect with me](https://www.linkedin.com/)

---

<p align="center">
  <b>⭐ If you find this project useful, please consider starring the repository!</b>
  <br/>
  <sub>Exploring the engineering principles behind reliable and scalable AI knowledge systems.</sub>
</p>
