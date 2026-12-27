# 🛠️ IT HelpDesk Copilot: Agentic RAG for Enterprise Support

> Ask an IT question in plain English. The copilot checks company documents first, judges whether they are good enough, and searches the web only when they are not.

**Built with:** LangGraph · FastAPI · Pinecone · Groq · Tavily · HuggingFace · HTML/CSS/JS

---

## 📌 The Problem

NovaRetail, a fictional retailer with 3,000 employees, keeps its IT knowledge in many places: VPN guides, password and MFA rules, software policies and service-desk runbooks.

Employees struggle to find the right page, so they raise tickets for questions that are already answered. A plain chatbot is risky too, because it can invent an answer that sounds correct.

**This copilot aims to:**

- answer from trusted company documents whenever possible
- check the quality of evidence before using it
- clearly label answers that come from the public web
- show how each answer was reached

---

## 🧠 How It Thinks

A basic RAG system retrieves and then generates. This one makes a decision at each stage.

```mermaid
flowchart TD
    Q([Question]) --> R{Needs IT knowledge?}
    R -- No --> D([Direct reply])
    R -- Yes --> K[Search company KB]
    K --> G1{Evidence good enough?}
    G1 -- Yes --> A1([Answer from KB])
    G1 -- No --> W[Search the web with Tavily]
    W --> G2{Evidence good enough?}
    G2 -- Yes --> A2([Answer with web warning])
    G2 -- No --> T{Retries left?}
    T -- Yes --> RW[Rewrite the query]
    RW --> K
    T -- No --> F([Report insufficient evidence])
```

---

## ⚙️ Tech Stack

| Component | Tool | Job |
|---|---|---|
| Orchestration | LangGraph | Controls state, routing and retries |
| Language model | Groq | Routes, grades, rewrites and answers |
| Embeddings | `all-MiniLM-L6-v2` | Turns text into 384-dimension vectors locally |
| Knowledge base | Pinecone | Stores and searches company documents |
| Web fallback | Tavily | Finds current public information |
| Backend | FastAPI | Serves the REST API |
| Frontend | HTML, CSS, JavaScript | Chat screen and document upload |
| Logging | SQLite | Records each decision path |
| Deployment | Docker | Packages the app |

---

## 📂 Repository Layout

```text
.
├── app/
│   ├── api/routes.py          # Chat, health and ingestion endpoints
│   ├── core/                  # Settings and logging
│   ├── rag/                   # Graph state, vector store, workflow
│   ├── services/              # Audit log and document ingestion
│   └── main.py                # FastAPI entry point
├── data/sample_kb/            # Sample company documents
├── static/                    # CSS and JavaScript
├── templates/index.html       # Web interface
├── tests/                     # Tests
├── .env.example
├── Dockerfile
├── ingest_sample_kb.py
├── requirements.txt
└── run.py
```

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/DataDruid-09/Rag-Agentic-Enterprise-IT-Support-Project-.git
cd Rag-Agentic-Enterprise-IT-Support-Project-
```

### 2. Create an environment

```bash
python -m venv venv
venv\Scripts\activate          # Windows
source venv/bin/activate       # macOS / Linux
pip install -r requirements.txt
```

### 3. Add your keys

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_key
TAVILY_API_KEY=your_tavily_key
PINECONE_API_KEY=your_pinecone_key

PINECONE_INDEX_NAME=fde-it-support-rag
PINECONE_NAMESPACE=company-it-kb
GROQ_MODEL=openai/gpt-oss-20b
EMBEDDING_MODEL=sentence-transformers/all-MiniLM-L6-v2

ADMIN_API_KEY=****************************************
APP_ENV=development
```

> 🔒 Keep `.env` in `.gitignore` and never commit real keys.

### 4. Load the sample documents

```bash
python ingest_sample_kb.py
```

### 5. Start the app

```bash
python run.py
```

- Web app: http://127.0.0.1:8000
- API docs: http://127.0.0.1:8000/docs

---

## 💬 Try These Questions

| Ask this | What it shows | Expected route |
|---|---|---|
| Hello! | No search needed | Direct reply |
| How do I connect to the company VPN from home? | Internal answer | Company KB |
| Can IT support ask me to share my MFA code? | Company policy | Company KB |
| What is the latest Microsoft Teams outage guidance? | Current information | KB, then web |
| My work chat app is acting strange after an update. | Vague query | May rewrite and retry |

Actual routes can vary with your documents and the model's grading.

---

## 📤 Adding Documents

Use **Add Company Document** in the sidebar and enter your `ADMIN_API_KEY`. Supported formats are PDF, TXT, MD and DOCX.

Each file is validated, split into chunks, embedded and indexed in Pinecone, so it becomes searchable without code changes.

---

## 🔌 API Reference

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/api/health` | Health check |
| `POST` | `/api/chat` | Ask a question |
| `POST` | `/api/ingest` | Upload a document (needs `X-Admin-Key` header) |

**Sample request**

```json
{ "question": "How do I reset my company password?" }
```

**Sample response**

```json
{
  "answer": "...",
  "source_used": "private_kb",
  "trace": [
    "Router → KB",
    "Private KB retrieval → 4 chunks",
    "KB evidence grade → GOOD",
    "Answer generation → PRIVATE KB"
  ],
  "citations": []
}
```