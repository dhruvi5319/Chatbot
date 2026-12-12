# DocuChat

DocuChat is a full-stack AI app for chatting with your own documents. Upload a PDF, Word file or text file, then ask questions in plain English. DocuChat looks for the answer in your documents first. If none of them covers the question, it searches the web and says which source it used.

It is a retrieval-augmented generation (RAG) app with three parts:

| Part | Folder | Stack | Port |
|---|---|---|---|
| Web app | `src/` | React, TypeScript, Vite, Tailwind CSS, shadcn/ui | 8080 |
| Auth and API server | `api/` | Node.js, Express, MongoDB (Mongoose), JWT | 5001 |
| AI backend | `backend/` | Python, FastAPI, OpenAI, Pinecone, Serper | 5002 |

## How it works

```mermaid
flowchart LR
    U[User] --> FE[React web app<br/>:8080]
    FE -- register / login --> API[Express API<br/>:5001]
    API --> DB[(MongoDB<br/>users)]
    FE -- upload document / ask question --> AI[FastAPI AI backend<br/>:5002]
    AI -- embeddings + answers --> OAI[OpenAI]
    AI -- store / search vectors --> PC[(Pinecone)]
    AI -- web fallback --> WEB[Serper<br/>Google Search]
    AI -- new document notice --> API
```

**Uploading a document**
1. The user uploads a file from the dashboard.
2. The AI backend extracts the text. It supports PDF, DOCX, TXT, MD and HTML.
3. It turns the text into an embedding with OpenAI `text-embedding-3-small` and stores it in Pinecone along with the text.

**Asking a question**
1. The question is embedded and matched against Pinecone to find the 3 closest documents.
2. If no document matches, the backend runs a web search through Serper instead.
3. GPT-4 writes a short answer from that context. The response includes `source: "documents"` or `source: "web"`, so the UI can show where the answer came from.

**Accounts**
Users register and log in through the Express server. Passwords are hashed with bcrypt and stored in MongoDB, and sessions use JWT tokens. The dashboard is behind a protected route.

## Features

- Landing page, registration and login
- Protected dashboard with document upload and a document list
- Chat with answers grounded in your uploaded documents
- Falls back to web search when your documents don't cover the question
- Responsive UI built with shadcn/ui components

## Project structure

```
.
├── src/                    # React frontend
│   ├── components/
│   │   ├── Landing/        # Hero, Features, HowItWorks, Header, Footer
│   │   ├── Dashboard/      # DocumentUploader, DocumentList
│   │   ├── ChatInterface.tsx
│   │   └── ui/             # shadcn/ui components
│   ├── pages/              # Landing, Auth (Login/Register), Dashboard
│   ├── providers/          # AuthProvider (session state)
│   └── lib/auth.ts         # auth API calls
├── api/                    # Express server
│   ├── controllers/        # register, login, current user
│   ├── middleware/auth.js  # JWT check
│   ├── models/             # User, Document (Mongoose)
│   ├── routes/             # /api/auth, /api/documents
│   └── server.js           # also proxies chat and document requests to FastAPI
└── backend/                # FastAPI AI service
    └── app/
        ├── routes/         # /api/chat/ask, /api/documents
        ├── services/       # embeddings, Pinecone storage/search, OpenAI chat, web search
        └── main.py
```

## Getting started

### Prerequisites
- Node.js 18+ and npm
- Python 3.9+
- A MongoDB database (local or Atlas)
- API keys for OpenAI, Pinecone and Serper
- A Pinecone index with **1536 dimensions** (to match `text-embedding-3-small`)

### 1. AI backend (port 5002)
```bash
cd backend
pip install -r requirements.txt
cp .env.example .env        # add OPENAI_API_KEY, PINECONE_API_KEY, PINECONE_INDEX_NAME, SERPER_API_KEY, MONGO_URI
uvicorn app.main:app --port 5002 --reload
```

### 2. Install Node dependencies
The web app and the Express server share one `package.json`, so from the repo root run:
```bash
npm install
```

### 3. Auth and API server (port 5001)
```bash
cd api
cp .env.example .env        # add MONGO_URI and JWT_SECRET
node server.js
```

### 4. Web app (port 8080)
From the repo root:
```bash
npm run dev
```
Then open http://localhost:8080.

## API reference

**Express server (`:5001`)**

| Method | Route | Description |
|---|---|---|
| POST | `/api/auth/register` | Create an account |
| POST | `/api/auth/login` | Log in and get a JWT |
| GET | `/api/auth/me` | Current user (requires a token) |
| GET | `/api/documents` | List stored documents (proxied from FastAPI) |
| POST | `/api/documents/upload` | Upload a document (requires a token, forwarded to FastAPI) |
| POST | `/api/chat/ask` | Ask a question (proxied to FastAPI) |
| GET | `/api/health` | Health check |

**FastAPI backend (`:5002`)**

| Method | Route | Description |
|---|---|---|
| POST | `/api/documents/upload` | Extract text, embed it and store it in Pinecone |
| GET | `/api/documents` | List documents in the Pinecone index |
| POST | `/api/chat/ask` | `{ "question": "..." }` → `{ "answer": "...", "source": "documents" \| "web" }` |

## Current limitations and next steps

- **No chunking:** Each document is stored as one embedding, so long documents lose detail in search. Splitting documents into overlapping chunks would improve answer quality.
- **Documents aren't per user:** All uploads go into one shared Pinecone index. The `Document` model already has a `userId` field that could be used to filter results by user.
- **Hardcoded URLs:** Service addresses are written as `localhost` in the code. Moving them to environment variables would make deployment easier.
- **Old OpenAI library:** The backend uses the pinned `openai==0.28` SDK. Upgrading to the current SDK would mean updating the chat and embedding calls.

## Credits

The AI backend was built together with [Namita Chougule](https://github.com/NamitaChougule17). Its original repository is [Pinecone-Web-Search](https://github.com/NamitaChougule17/Pinecone-Web-Search), and its commit history is kept in this repo.
