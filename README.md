# Enterprise RAG Knowledge Base Q&A System

> A production-style **Retrieval-Augmented Generation (RAG)** chatbot for internal document Q&A. Upload PDF or TXT files, ask questions in natural language, and receive answers grounded in your knowledge base—with expandable source citations and honest “no answer” responses when documents lack relevant information.

---

## Demo Video

**Watch the full walkthrough:**

[![Demo Video](https://img.youtube.com/vi/AnRZJwOezqA/maxresdefault.jpg)](https://youtu.be/AnRZJwOezqA)

**Direct link:** https://youtu.be/AnRZJwOezqA

The demo covers document upload, semantic retrieval, AI-generated answers, source traceability, and hallucination-safe behavior when a question falls outside the uploaded content.

---

## Overview

This project is an end-to-end **enterprise knowledge-base assistant** built with a modern full-stack architecture. It is designed for teams that need reliable Q&A over internal documents—not generic chatbot replies.

Typical use cases include:

- HR policy and employee handbook Q&A  
- Product documentation and FAQ search  
- Internal SOPs, compliance guides, and training materials  
- Any scenario where answers must be **traceable to source documents**

The system ingests documents, splits them into searchable chunks, embeds them into a vector database, and uses an LLM only after relevant context has been retrieved—significantly reducing hallucination compared to a plain chatbot.

---

## Key Features

| Feature | Description |
|---------|-------------|
| **Multi-format document upload** | Supports PDF (via pdfplumber) and TXT; single or batch upload |
| **Intelligent text chunking** | `RecursiveCharacterTextSplitter` with configurable chunk size and overlap |
| **Semantic vector search** | OpenAI Embeddings + Chroma vector store with Top-K retrieval |
| **LLM-powered Q&A** | Answers are generated strictly from retrieved context |
| **Relevance grading** | Optional LLM-based grader rejects weak matches before answering |
| **Source citations** | Every answer can expand to show the exact retrieved document excerpts |
| **Honest “no answer” behavior** | When documents do not contain relevant information, the system says so instead of inventing facts |
| **Streaming & non-streaming APIs** | `/api/chat` (SSE token stream) and `/api/ask` (JSON response) |
| **File management UI** | Dedicated page to upload, replace, and delete knowledge-base documents |
| **API key authentication** | Protected endpoints require `x-api-key` header |
| **Docker deployment** | One-command deployment with Chroma, backend, and frontend services |
| **Modern UI** | React + TypeScript + Tailwind CSS, responsive card-style chat interface |

---

## What the Demo Shows

The video walkthrough uses a sample document (**Everyday Life Guide Demo PDF**) to demonstrate two important RAG behaviors:

### Answerable questions (document contains the facts)

Examples shown in the demo:

- *Is chocolate safe for dogs?*  
- *What is the 3-2-1 backup rule?*  
- *How much exercise do adults need per week?*

For these questions, the system retrieves matching excerpts, generates a clear answer, and lets the user expand **Reference Sources** to verify the original text.

### Unanswerable questions (document does not contain the facts)

Examples shown in the demo:

- *How do I apply for a mortgage to buy a house?*  
- *What is the recipe for chocolate cake?*  
- *How do I change a flat tire on my car?*

For these questions, the system responds that **no relevant information was found in the knowledge base**—demonstrating hallucination control that plain LLM chatbots often fail to provide.

---

## Architecture

```
┌──────────────┐     ┌──────────────┐     ┌─────────────────┐
│   Browser    │────▶│   Frontend   │────▶│  FastAPI Backend │
│              │     │ React + Vite │     │  Upload / Ask    │
└──────────────┘     └──────────────┘     └────────┬────────┘
                                                    │
                     ┌──────────────────────────────┼──────────────────────────┐
                     │                              │                          │
                     ▼                              ▼                          ▼
              ┌─────────────┐              ┌──────────────┐           ┌──────────────┐
              │   Uploads   │              │    Chroma    │           │   OpenAI     │
              │  PDF / TXT  │              │ Vector Store │           │ Chat + Embed │
              └─────────────┘              └──────────────┘           └──────────────┘
```

### RAG pipeline

1. **Ingest** — Upload PDF/TXT → extract text → split into chunks  
2. **Index** — Embed chunks with OpenAI Embeddings → store in Chroma  
3. **Retrieve** — On each question, perform semantic Top-K search  
4. **Grade** — Optional relevance check ensures retrieved excerpts can actually answer the question  
5. **Generate** — LLM produces an answer using only the retrieved context  
6. **Cite** — Original source excerpts are returned alongside the answer  

---

## Tech Stack

### Backend

| Technology | Purpose |
|------------|---------|
| **FastAPI** | Async REST API, OpenAPI docs, routing |
| **LangChain** | Text splitting, embeddings, Chroma integration |
| **Chroma** | Vector database for semantic search |
| **OpenAI API** | Chat completion + text embeddings |
| **pdfplumber** | PDF text extraction |
| **Uvicorn** | ASGI server |

### Frontend

| Technology | Purpose |
|------------|---------|
| **React 18** | UI framework |
| **TypeScript** | Type-safe components |
| **Vite** | Dev server and production build |
| **Tailwind CSS v4** | Responsive, modern styling |
| **React Router** | Chat page + file management page |

### DevOps

| Technology | Purpose |
|------------|---------|
| **Docker Compose** | Multi-service deployment (Chroma + backend + frontend/nginx) |
| **Nginx** | Static hosting and `/api` reverse proxy in production |

---

## API Overview

All protected endpoints require the header:

```http
x-api-key: <your-api-key>
```

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/upload` | POST | Upload one or more PDF/TXT files; returns chunk counts per file |
| `/api/sources` | GET | List indexed file names |
| `/api/sources/{filename}` | DELETE | Remove a file and its vectors from the knowledge base |
| `/api/ask` | POST | Non-streaming Q&A; returns answer + source excerpts |
| `/api/chat` | POST | Streaming Q&A via Server-Sent Events (SSE) |
| `/health` | GET | Health check (no auth required) |

---

## Deployment Options

The project supports two deployment paths:

| Mode | Best for |
|------|----------|
| **Local dev scripts** | Quick demo on a developer machine (`start.sh` / `start.bat`) |
| **Docker Compose** | Production-like demo or internal pilot deployment |

Docker Compose runs three services:

- **chroma** — persistent vector database  
- **backend** — FastAPI RAG pipeline  
- **frontend** — React app served by Nginx with API proxy  

Uploaded files and vector data are persisted on the host via Docker volumes.

---

## Demo Materials

| Asset | Location | Description |
|-------|----------|-------------|
| **Demo video** | [YouTube](https://youtu.be/AnRZJwOezqA) | Full product walkthrough |
| **Demo PDF** | `docs/Everyday_Life_Guide_Demo.pdf` | Sample knowledge-base document used in the demo |
| **Demo Q&A script** | `docs/demo-script-en.md` | Curated answerable / unanswerable questions for recording or live demos |

---

## Why This Matters for RAG Projects

This demo reflects practices commonly required in real client work:

- **Grounded answers** — LLM responses are constrained to retrieved documents  
- **Traceability** — Users can inspect source excerpts behind each answer  
- **Hallucination control** — Relevance grading + explicit “no answer” responses  
- **Document lifecycle** — Upload, replace, and delete files from the knowledge base  
- **API-first design** — Easy to integrate into Slack, Teams, or custom portals  
- **Deployable stack** — Docker-ready for staging and internal pilots  

---

## Project Scope & Timeline

This project was built as a **portfolio demonstration** of a RAG chatbot suitable for enterprise knowledge-management scenarios. The architecture and feature set align with typical **1-month freelance deliverables**: document ingestion, vector search, conversational Q&A, source citations, and deployable packaging.

---

## Source Code Access

This public showcase repository contains **project documentation and demo materials only**.

Full source code is available upon project agreement or NDA. If you are reviewing this project for a freelance or consulting engagement, feel free to reference:

- This README  
- The [demo video](https://youtu.be/AnRZJwOezqA)  
- The included demo PDF and Q&A script  

---

## License

Documentation and demo materials in this showcase repository are provided for portfolio and evaluation purposes. Source code licensing is discussed separately upon engagement.

---

*Last updated: June 2025*
