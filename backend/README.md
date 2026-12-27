# Parth AI Portfolio Assistant API

Lightweight FastAPI RAG backend for Parth Kulkarni's portfolio chatbot. Uses in-memory **BM25 + TF-IDF hybrid retrieval** over `knowledge_base/*.md` (~50 MB RAM, ideal for **Render Free Tier**) paired with **Gemini 2.5 Flash** (`gemini-2.5-flash`) for grounded answer generation.

## Environment Variables

- `GEMINI_API_KEY` *(recommended)*: Enables Gemini 2.5 Flash grounded generation. Without it, the backend runs deterministic synthesis over the knowledge base.

## Endpoints

- `GET /` — Service status & endpoint index
- `GET /api/health` — Health check & indexed chunk count
- `POST /api/chat` — RAG chat endpoint
- `POST /api/reload-kb` — Reload markdown files from `knowledge_base/*.md`
- `GET /docs` — Interactive Swagger UI
