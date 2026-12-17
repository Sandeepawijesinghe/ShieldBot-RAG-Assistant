# 🛡️ ShieldBot — Commercial-Level RAG Assistant

**An AI-powered Retrieval-Augmented Generation (RAG) assistant for insurance customer support.**

Built as part of the **Noob Dev AI & Agentic Engineering Professional 3.0 — 2026** program.

## 📌 Project Overview

ShieldBot is an insurance customer-support assistant designed for the fictional company **Ceylon Shield Insurance PLC**.

It uses Retrieval-Augmented Generation (RAG) to retrieve relevant information from company documents and generate grounded responses with source citations.

## 🏗️ Architecture

```text
User Question
     |
     v
Guardrail Classification
     |
     v
Query Rewriting & Conversation Memory
     |
     v
Metadata & Audience Filtering
     |
     v
Hybrid Retrieval
(BM25 + Vector Search)
     |
     v
LLM Reranking
     |
     v
Grounded Answer Generation
     |
     v
Source Citations
     |
     v
Gradio User Interface
```

## ✨ Key Features

- **R1 — Smart Document Ingestion:** Markdown document loading and YAML metadata parsing.
- **R2 — Structure-aware Chunking:** Heading-based chunking while preserving tables.
- **R3 — Version Control:** Excludes superseded and inactive documents.
- **R4 — Audience Control:** Separates customer-facing and internal information.
- **R5 — Hybrid Retrieval:** Combines BM25 keyword search and vector embeddings.
- **R6 — Reranking:** Uses an LLM to improve retrieved passage relevance.
- **R7 — Query Rewriting & Memory:** Supports contextual follow-up questions.
- **R8 — Grounded Answers:** Generates responses using retrieved context with citations.
- **R9 — Guardrails:** Handles out-of-scope requests, sensitive information and human handoff.
- **R10 — Evaluation:** Evaluates retrieval, answer correctness and guardrail performance.
- **R11 — Gradio Interface:** Provides an interactive customer-support interface.

### ⭐ Bonus Features

- Staff mode
- Token-by-token response streaming
- Premium calculator using deterministic Python calculations and function calling
- User feedback collection and logging

## 🧰 Technology Stack

| Component | Technology |
|---|---|
| Language | Python |
| LLM | OpenAI API |
| Embeddings | text-embedding-3-small |
| Keyword Retrieval | BM25 |
| Vector Operations | NumPy |
| Data Processing | Pandas |
| Metadata Parsing | PyYAML |
| User Interface | Gradio |
| Environment Management | python-dotenv |

## 📊 Evaluation Results

| Metric | Result |
|---|---:|
| Evaluation Questions | 20 |
| Hit Rate@5 | 90% |
| Eligible Retrieval Hit Rate@5 | 100% (17/17) |
| MRR | 0.90 |
| Eligible MRR | 1.00 |
| Average Answer Correctness | 4.3/5 |
| Guardrail Tests | 100% (3/3) |

*Results reflect the recorded project evaluation tests.*

## 🚀 Setup Instructions

### 1. Clone the repository

```bash
git clone https://github.com/Sandeepawijesinghe/ShieldBot-RAG-Assistant.git
cd ShieldBot-RAG-Assistant
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure environment variables

Create a `.env` file in the project directory:

```env
OPENAI_API_KEY=your_openai_api_key
OPENAI_CHAT_MODEL=gpt-4o-mini
OPENAI_EMBED_MODEL=text-embedding-3-small
```

Never commit your actual `.env` file or API keys.

### 4. Add the authorized knowledge base

Obtain the project knowledge base through the authorized course materials and place it locally in the required project directory.

**The supplied knowledge base and evaluation materials are intentionally excluded from this public repository.**

### 5. Run the notebook

Open `ShieldBot_Final.ipynb` in Jupyter Notebook or VS Code and execute the cells in order after completing the setup.

## 🔐 Security & Privacy

- API keys are stored in environment variables.
- `.env` files are excluded through `.gitignore`.
- Supplied course knowledge-base and evaluation files are not included in the repository.
- Private course materials should remain private.

## 📁 Repository Structure

```text
ShieldBot-RAG-Assistant/
│
├── ShieldBot_Final.ipynb
├── requirements.txt
├── README.md
└── .gitignore
```

## 🎯 Project Objective

To demonstrate the practical implementation of a commercial-style RAG assistant with hybrid retrieval, contextual conversation memory, grounded responses, safety guardrails, evaluation and an interactive interface.

---

**Project:** ShieldBot — Commercial-Level RAG Assistant  
**Program:** Noob Dev AI & Agentic Engineering Professional 3.0 — 2026  
**Repository:** [ShieldBot-RAG-Assistant](https://github.com/Sandeepawijesinghe/ShieldBot-RAG-Assistant)
