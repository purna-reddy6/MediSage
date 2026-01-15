# MediSage

> An **offline** Retrieval-Augmented Generation (RAG) chatbot that answers
> questions from a custom medical textbook PDF — no internet, no API keys, no
> data leaving your machine.

![Python](https://img.shields.io/badge/Python-3.9%2B-blue)
![LangChain](https://img.shields.io/badge/Orchestration-LangChain-green)
![FAISS](https://img.shields.io/badge/Vector%20Search-FAISS-orange)
![Streamlit](https://img.shields.io/badge/UI-Streamlit-red)

## Overview

This project lets a clinician or student query a medical textbook in natural
language and get grounded answers drawn directly from the source material. It
runs entirely locally using a quantized HuggingFace model, making it suitable
for privacy-sensitive medical settings where data cannot be sent to external
APIs.

## Features

- **Fully offline** RAG pipeline — no internet or API keys required
- **PDF ingestion** with semantic chunking and FAISS vector search
- **Local LLM** via HuggingFace (`tiiuae/falcon-rw-1b`)
- **Sentence-Transformers** embeddings (`all-MiniLM-L6-v2`)
- **Streamlit UI** for interactive Q&A
- Privacy-friendly and cost-free

## Architecture

```
PDF textbook ──> ingest.py ──> chunk + embed ──> FAISS index
                                                      │
User question ──> Streamlit UI ──> retriever ──> Falcon LLM ──> grounded answer
```

## Project Structure

```
app/
  ingest.py    # Loads the PDF, chunks it, builds the FAISS index
  chatbot.py   # Loads embeddings + local Falcon LLM, builds the RAG chain
  ui.py        # Streamlit chat interface
data/
  textbook.pdf # Source medical knowledge base
```

## Setup

```bash
pip install -r requirements.txt

# 1. Build the vector index from the textbook (run once)
python app/ingest.py

# 2. Launch the chat UI
streamlit run app/ui.py
```

The first run downloads the Falcon and embedding models from HuggingFace; after
that the system works fully offline.

## Tech Stack

| Component       | Choice                                   |
|-----------------|------------------------------------------|
| Orchestration   | LangChain                                |
| LLM             | Falcon-RW-1B (HuggingFace Transformers)  |
| Embeddings      | all-MiniLM-L6-v2                         |
| Vector store    | FAISS                                    |
| Interface       | Streamlit                                |
| Ingestion       | PyPDF                                    |

## Note

This is an educational prototype. It is **not** a medical device and must not
be used for diagnosis or treatment decisions.
