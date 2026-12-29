# TracePath — Unified Search Engine

A hackathon prototype that searches across GitHub, Slack and Google Drive from one place, and explores results as a graph.

**Live demo:** https://eclipse-final.vercel.app

## The problem

In a company, the answer to a question can sit in a GitHub repo, a Slack thread or a Google Drive file. People search each tool separately. This project was built at the Eclipse hackathon to try one search box and a knowledge graph over these sources.

## Demo

- Live frontend: https://eclipse-final.vercel.app
- Backend API docs (local): http://127.0.0.1:8000/docs

## Tech Stack

- **Backend:** Python, FastAPI, uvicorn, httpx, Neo4j driver, python-dotenv
- **Graph:** Neo4j, with automatic in-memory mock data fallback when Neo4j is not reachable
- **Frontend:** React 18, Vite
- **Deploy:** Vercel for the frontend, Docker for the backend
- **APIs:** GitHub REST, Slack Web API, Google Drive API

## Features

- Search GitHub (code, repos, issues, commits, users) and configure tokens at runtime.
- Search Slack messages, files, channels and users with user tokens.
- Search Google Drive files, folders, shared drives, comments and revisions.
- Unified search across GitHub, Slack and Google Drive in one request.
- Indexed search: ingest results from live providers into a local SQLite index, then query it quickly.
- Provider health endpoint showing which tokens are configured and reachable.
- Knowledge graph endpoints: `/graph`, `/expert`, `/dashboard`, plus ingest from a GitHub repo or a local JSON file.
- Frontend pages in `frontend/`: React app plus standalone HTML designs for dashboard, search results, file preview, mind map and home.

## How It Works

- `backend/main.py` creates the FastAPI app and registers routers for search, graph, expert, GitHub/Slack/Drive search, unified search, indexed search, provider health and ingestion.
- `backend/services/` contains one module per source. Each calls the provider API directly through httpx and normalizes results.
- `backend/services/graph_builder.py` writes nodes and edges to Neo4j. If Neo4j is down, it stores them in memory so demos still work.
- `backend/db/neo4j.py` manages the driver.
- The React frontend reads `VITE_API_BASE` (default `http://127.0.0.1:8000`) and calls the backend.

## Getting Started

### Backend

```bash
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
copy .env.example .env
uvicorn main:app --reload --port 8000
```

Open http://127.0.0.1:8000/docs. `backend/README.md` lists every endpoint.

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Set `VITE_API_BASE` to your backend URL when it is not localhost.

## Project Structure

```text
backend/
  main.py           FastAPI app and ingest endpoints
  api/              Search, graph, expert, GitHub data routes
  services/         GitHub, Slack, Drive, unified search, index, graph, health
  db/               Neo4j connection
  models/           Request and response schemas
  sample_data.json  Demo data
frontend/
  tracepath_enhanced.jsx   React app
  *.html                   HTML design prototypes
  main.jsx, index.html, vite.config.js
design.html         Early design file
```

## Environment Variables

Backend: `NEO4J_URI`, `NEO4J_USER`, `NEO4J_PASSWORD`, `GITHUB_TOKEN`, `SLACK_TOKEN`, `SLACK_TOKENS`, `GDRIVE_TOKEN`, `GDRIVE_TOKENS`, `SKIP_NEO4J`

Frontend: `VITE_API_BASE`

## Highlights

- Built a provider fallback design so demos work with or without Neo4j credentials.
- Added an indexed search layer that ingests live provider results and serves faster queries.
- Worked with three different provider APIs (GitHub, Slack, Google Drive) and normalized them into one result shape.

## Status

Hackathon prototype. Built for the Eclipse hackathon; the backend is a demo-quality project, not production software.
