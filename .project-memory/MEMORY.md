# Project memory
Shared memory for this folder. Before editing anything in `.project-memory/`, read `.project-memory/RULES.md`.
Asked about the project's past? If the answer isn't below or in a topic file, search `.project-memory/history/` for the key words before saying it isn't recorded.

## Overview
Veritrace: hallucination-aware RAG assistant (Agentic AI class, M1-P5). Backend `backend/` FastAPI + LangGraph agent (`app/agent/graph.py`), DeBERTa NLI + bge embeddings on CPU, ChromaDB/SQLite; LLM Groq gpt-oss-120b → backup Groq → Gemini. Frontend `frontend/` Next.js 16. Run `./start.sh`; tests `cd backend && pytest`. Deploys to EC2 on push to master.

## Current work
- Goal: class explainer PDF of the project
- Plan: none
- Done: `Desktop/Veritrace-Explained.pdf` (21 pages, outside repo).
- In progress:
- Next:
- Blockers / open questions:
- Updated: 2026-12-14, Claude

## Rules & gotchas
- Push to master = live EC2 deploy; keep unfinished work on a branch.

## Topics
- `history/`: what happened and why, one file per day; `history/SUMMARY.md` is one line per month. Search it, don't read it all (see RULES.md).
