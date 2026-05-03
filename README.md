# 🔍 Hallucination-Proof Research Assistant

> A RAG-based system that answers questions from uploaded PDFs and fact-checks every claim as Supported, Partial, or Hallucinated.

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![License](https://img.shields.io/badge/License-MIT-green)

## What It Does

Upload any PDF → ask questions → get answers with every claim verified against the source document.

- **"What are the key findings of this paper?"** → Generates answer + verifies each claim
- **"Summarize the methodology"** → Answer with trust score and color-coded fact check
- **"What limitations does the author mention?"** → Evidence-backed response with source references

Every claim is tagged:
- ✅ **Supported** — directly backed by the document
- 🟡 **Partial** — loosely related but adds unsupported details  
- ❌ **Hallucinated** — no basis in the source document

## Architecture

```
┌──────────────────────────────────┐
│          Upload PDF              │
└──────────────┬───────────────────┘
               ▼
┌──────────────────────────────────┐
│      PDF Parser + Chunker        │
│   (PyPDF → text → 500-word chunks)│
└──────────────┬───────────────────┘
               ▼
┌──────────────────────────────────┐
│     Embedding + Vector Store     │
│  (sentence-transformers → ChromaDB)│
└──────────────┬───────────────────┘
               ▼
┌──────────────────────────────────┐
│         User Question            │
└──────────────┬───────────────────┘
               ▼
┌──────────────────────────────────┐
│       Retriever                  │
│  (top-k relevant chunks from DB) │
└──────────────┬───────────────────┘
               ▼
┌──────────────────────────────────┐
│    LLM 1 — Answer Generator      │
│  (generates answer from context)  │
└──────────────┬───────────────────┘
               ▼
┌──────────────────────────────────┐
│  LLM 2 — Hallucination Detector  │
│  (verifies each claim vs source)  │
└──────────────┬───────────────────┘
               ▼
┌──────────────────────────────────┐
│        Streamlit UI              │
│  (answer + color-coded report)    │
└──────────────────────────────────┘
```

## Tech Stack

| Component | Technology |
|-----------|-----------|
| PDF Parsing | PyPDF2 |
| Embeddings | sentence-transformers (all-MiniLM-L6-v2) |
| Vector Store | ChromaDB |
| LLM | Ollama (Llama 3.2) / OpenAI GPT-4o-mini |
| UI | Streamlit |
| Language | Python 3.10+ |

## Quick Start

### 1. Install

```bash
git clone https://github.com/yourusername/hallucination-proof-rag.git
cd hallucination-proof-rag
pip install -r requirements.txt
```

### 2. Configure

```bash
cp .env.example .env
# Add your OpenAI key OR use Ollama (free):
# OLLAMA_BASE_URL=http://localhost:11434
# LLM_MODEL=llama3.2:3b
```

### 3. Run

```bash
streamlit run app.py
```

Upload a PDF, ask a question, and see the hallucination report.

## Project Structure

```
hallucination-proof-rag/
├── app.py                 # Streamlit UI
├── config.py              # Centralized configuration
├── pdf_processor.py       # PDF parsing and chunking
├── vector_store.py        # ChromaDB embedding and retrieval
├── answer_generator.py    # LLM answer generation
├── hallucination_checker.py  # Claim extraction + verification
├── requirements.txt       # Dependencies
├── .env.example           # Config template
└── README.md
```

## How the Hallucination Checker Works

1. **Claim Extraction** — LLM breaks the generated answer into individual factual claims
2. **Evidence Matching** — each claim is compared against retrieved source chunks
3. **Verdict Assignment** — each claim gets tagged as Supported, Partial, or Hallucinated
4. **Trust Score** — overall score (0-1) based on the ratio of supported claims
5. **Visual Report** — color-coded display in the UI

## Google Colab Setup

```python
# Cell 1: Install
!pip install streamlit chromadb sentence-transformers pypdf2 openai python-dotenv pyngrok
!curl -fsSL https://ollama.com/install.sh | sh

# Cell 2: Start Ollama
import subprocess, time
subprocess.Popen(["ollama", "serve"])
time.sleep(5)
!ollama pull llama3.2:1b

# Cell 3: Clone and run
!git clone https://github.com/yourusername/hallucination-proof-rag.git
%cd hallucination-proof-rag

import os
os.environ["OLLAMA_BASE_URL"] = "http://localhost:11434"
os.environ["LLM_MODEL"] = "llama3.2:1b"

# Cell 4: Launch
!streamlit run app.py --server.port 8501 --server.headless true &
!npx localtunnel --port 8501
```

## License

MIT
