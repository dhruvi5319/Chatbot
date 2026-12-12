# DocuChat AI backend (FastAPI)

Handles document ingestion and question answering for DocuChat.

- `POST /api/documents/upload` – extracts text (PDF, DOCX, TXT, MD, HTML), embeds it with OpenAI `text-embedding-3-small`, stores it in Pinecone
- `POST /api/chat/ask` – retrieves the top 3 matching chunks from Pinecone (falls back to Serper web search), answers with GPT-4

## Run

```bash
cd backend
pip install -r requirements.txt
cp .env.example .env   # fill in your keys
uvicorn app.main:app --port 5002 --reload
```

The React app (port 8080) and Node API (port 5001) expect this service on port 5002.

Originally built with Namita Chougule in [Pinecone-Web-Search](https://github.com/NamitaChougule17/Pinecone-Web-Search).
