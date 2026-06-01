# 🔌 RAG-as-a-Service — FastAPI Microservice

> A production-ready REST API wrapper around a Retrieval-Augmented Generation (RAG) pipeline. Ask questions against your documents from any app, language, or platform — just HTTP.

---

## Why This Exists

Most RAG tutorials end at a Jupyter notebook. This project goes one step further: **exposing RAG as a proper microservice** so it can plug into any system — a frontend, a mobile app, an n8n workflow, or another API.

This is the pattern used in real enterprise AI deployments. If you have an IBM API Connect background, this is that workflow — but with an LLM on the backend.

---

## What It Does

- Accepts a natural language question via `POST /ask`
- Retrieves relevant context chunks from a vectorstore
- Returns a grounded answer with source references
- Fully documented via auto-generated Swagger UI at `/docs`

---

## Architecture

```
Client (curl / Postman / Frontend / n8n)
            │
            │  POST /ask  {"question": "..."}
            ▼
┌──────────────────────────────┐
│        FastAPI App           │
│                              │
│  /ask  ──►  RAG Pipeline     │
│              │               │
│        ┌─────▼──────┐        │
│        │ Vectorstore │        │
│        │  (FAISS /  │        │
│        │  Chroma)   │        │
│        └─────┬──────┘        │
│              │ top-k chunks  │
│        ┌─────▼──────┐        │
│        │    LLM     │        │
│        │  (Ollama)  │        │
│        └─────┬──────┘        │
│              │               │
└──────────────┼───────────────┘
               │
               ▼
     {"answer": "...", "sources": [...]}
```

---

## Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/ask` | Ask a question against the loaded documents |
| `GET` | `/health` | Health check — confirms vectorstore is loaded |
| `GET` | `/docs` | Auto-generated Swagger UI |

### Request

```json
POST /ask
Content-Type: application/json

{
  "question": "What is the notice period in the contract?"
}
```

### Response

```json
{
  "answer": "The notice period is 30 days as stated in Section 4.2.",
  "sources": ["contract_2024.pdf — page 3", "contract_2024.pdf — page 7"]
}
```

---

## Tech Stack

| Component | Purpose |
|-----------|---------|
| **FastAPI** | REST API framework with auto-docs |
| **LangChain** | RAG pipeline orchestration |
| **FAISS / Chroma** | Local vectorstore |
| **Ollama** | Local LLM inference |
| **Pydantic** | Request/response validation |
| **Uvicorn** | ASGI server |

---

## Setup

### 1. Clone the repo

```bash
git clone https://github.com/YOUR_USERNAME/rag-as-a-service.git
cd rag-as-a-service
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure environment

```bash
cp .env.example .env
```

```env
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_MODEL=llama3
VECTORSTORE_PATH=./vectorstore
DOCS_PATH=./documents
```

### 4. Ingest your documents

```bash
python ingest.py --docs ./documents
```

This chunks your PDFs/text files, embeds them, and saves the vectorstore locally.

### 5. Start the API

```bash
uvicorn main:app --reload --port 8000
```

Visit `http://localhost:8000/docs` for the interactive Swagger UI.

---

## Project Structure

```
rag-as-a-service/
├── main.py               # FastAPI app — routes & startup
├── rag.py                # RAG logic: load_vectorstore(), ask_question()
├── ingest.py             # Document ingestion & embedding pipeline
├── models.py             # Pydantic request/response schemas
├── documents/            # Drop your PDFs/text files here
├── vectorstore/          # Auto-generated after ingestion
├── requirements.txt
├── .env.example
└── README.md
```

---

## Usage Examples

### curl

```bash
curl -X POST http://localhost:8000/ask \
  -H "Content-Type: application/json" \
  -d '{"question": "What are the payment terms?"}'
```

### Python

```python
import requests

res = requests.post("http://localhost:8000/ask", json={
    "question": "Summarise the key risks in this document"
})
print(res.json()["answer"])
```

### n8n HTTP Node

Point an HTTP Request node at `POST http://localhost:8000/ask` with a JSON body — no code required.

---

## The Core Code

The entire API surface is intentionally lean:

```python
from fastapi import FastAPI
from rag import ask_question, load_vectorstore
from models import QuestionRequest, AnswerResponse

app = FastAPI(title="RAG Microservice")
vs = load_vectorstore()

@app.get("/health")
def health():
    return {"status": "ok", "vectorstore": "loaded"}

@app.post("/ask", response_model=AnswerResponse)
def ask(req: QuestionRequest):
    return ask_question(req.question, vs)
```

Clean, typed, documented automatically. This is the point.

---

## Connection to Enterprise API Patterns

This project maps directly to patterns used in API management platforms:

- **Versioning** — add `/v1/` prefix, swap RAG backend without breaking consumers
- **Auth** — drop in FastAPI's `HTTPBearer` for token-based access
- **Rate limiting** — add `slowapi` middleware, same as APIC throttling policies
- **Gateway-ready** — deploy behind Kong, AWS API Gateway, or IBM APIC as-is

---

## Roadmap

- [ ] Add API key authentication
- [ ] Support streaming responses (`/ask/stream`)
- [ ] Docker + docker-compose setup
- [ ] Swap vectorstore backend via config (FAISS ↔ Chroma ↔ Pinecone)
- [ ] POST `/ingest` endpoint to upload documents at runtime

---

## License

MIT
