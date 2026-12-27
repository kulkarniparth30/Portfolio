---
title: Parth AI Portfolio Backend
emoji: 🤖
colorFrom: purple
colorTo: indigo
sdk: docker
app_port: 8000
pinned: false
---

# Parth AI Portfolio Assistant API

FastAPI + FAISS + SentenceTransformers (`all-MiniLM-L6-v2`) RAG backend for Parth Kulkarni's portfolio chatbot, with optional Gemini (`gemini-2.5-flash`) generation.

## Environment Variables / Secrets

- `GEMINI_API_KEY` *(optional)*: Add in **Settings → Variables and secrets** to enable Gemini 2.5 Flash grounded generation. Without it, the backend runs in `FAISS-Semantic-Retrieval` mode.

## Endpoints

- `GET /` — Service status & endpoint index
- `GET /api/health` — Health check & indexed chunk count
- `POST /api/chat` — RAG chat endpoint
- `POST /api/reload-kb` — Rebuild FAISS index from `knowledge_base/*.md`
- `GET /docs` — Interactive Swagger UI
