# GeoMind AI 🌍

**AI-powered agentic GIS platform for geospatial analysis, built on open-source data and tools.**

🔗 **Live:** https://geo-mind-by-prabh.vercel.app

## Features

- 🗺️ **Browser GIS workspace:** interactive OpenLayers map with street and satellite basemaps that starts at your live location
- 🔎 **Discovery:** find hospitals, schools and other features around any point with OpenStreetMap (Overpass)
- 📐 **Spatial analysis:** buffers, nearest-feature search, spatial queries and intersections (Shapely, pyproj)
- 🧭 **Routing:** routes between picked points via OSRM
- 📊 **Site suitability:** multi-criteria decision analysis (MCDA) with sensitivity checks
- 🤖 **Ask AI agent:** a tool-calling LLM agent that discovers features, finds the nearest ones, creates buffers and runs spatial queries, streaming each step as it works
- 📑 **Research mode:** plan → execute → insights → downloadable **PDF/DOCX** reports
- 🔌 **Pluggable LLMs:** run with no LLM, a local model through **Ollama**, or any OpenAI-compatible API

## Tech stack

| Part | Tech |
|---|---|
| Frontend | React, TypeScript, Vite, OpenLayers, Tailwind CSS |
| Backend | Python, FastAPI, Pydantic, Shapely, pyproj, httpx |
| Data | OpenStreetMap (Overpass), OSRM |
| AI | Tool-calling agent; Ollama or OpenAI-compatible LLMs |
| Reports | ReportLab (PDF), python-docx (DOCX) |
| Testing | pytest, end-to-end tests |

## Project structure

```
backend/    # FastAPI: routers (analysis, discovery, routing, agent, research) and services
frontend/   # React + TypeScript + OpenLayers app
e2e/        # end-to-end tests
```

## Getting started

**Backend**

```bash
cd backend
python -m venv .venv
.venv/bin/pip install -r requirements-dev.txt
cp .env.example .env
.venv/bin/uvicorn app.main:app --reload --env-file .env
```

Set `LLM_PROVIDER` in `.env` to `none`, `ollama` (local) or `remote` (OpenAI-compatible). See [backend/README.md](backend/README.md) for the agent and research APIs.

**Frontend**

```bash
cd frontend
npm install
npm run dev     # set VITE_API_BASE_URL to the backend URL in production
```

---

Built by [Prabhjot Singh](https://www.linkedin.com/in/pr7bh/) · [Portfolio](https://prabhjotsinghrainu.vercel.app/)
