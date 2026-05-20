# DebateForge A.I. Studio

Two AI personas. One debate. Zero chill.

Pick your fighters, enter a topic, and watch AI characters clash in a structured debate — with fallacy detection, human intervention, and an AI judge to crown the winner. Runs entirely locally via Ollama; no paid APIs required.

---

## Features

- **4 AI Personas** — The Professor, The Aggressor, The Philosopher, and The Troll each have distinct debate styles and personalities
- **Human Intervention** — Interrupt the debate at any time, submit your own argument, and get it steelmanned before re-entering the ring
- **Fallacy Detection** — The system flags logical fallacies in arguments automatically
- **Steelmanning** — User arguments are strengthened into their best possible form before being addressed
- **AI Judge** — Request a verdict at any point; the judge evaluates the transcript and declares a winner with reasoning
- **Leaderboard** — Tracks wins per persona with their latest victory brag across sessions
- **Web Speech API TTS** — Voices are synthesized in-browser with persona-tuned pitch and rate; no external TTS service needed

---

## Architecture

```
DebateForge/
├── backend/          # FastAPI + Ollama AI engine
│   ├── main.py       # REST API (debate sessions, judging, persona stats)
│   ├── ai_engine.py  # Ollama-backed rebuttal, fallacy detection, steelmanning
│   ├── requirements.txt
│   └── test_*.py
└── frontend/         # Next.js 16 + TypeScript + Tailwind CSS
    ├── app/          # Pages (home, /debate)
    ├── components/   # UI — debate stage, control panel, transcript, judge results
    ├── lib/          # API client, persona config
    └── types/        # Shared TypeScript interfaces
```

---

## Prerequisites

- [Ollama](https://ollama.com) installed and running locally
- A pulled model (e.g. `ollama pull llama3`)
- Python 3.10+
- Node.js 18+

---

## Setup

### Backend

```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload
```

The API will be available at `http://localhost:8000`.

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:3000` in your browser.

---

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/debate/start` | Start a new debate session |
| POST | `/api/debate/next` | Advance to the next turn |
| POST | `/api/debate/interrupt` | Submit a human argument |
| POST | `/api/debate/judge` | Request a final verdict |
| GET | `/api/personas/stats` | Fetch the leaderboard |

---

## Tech Stack

| Layer | Stack |
|-------|-------|
| Frontend | Next.js 16, React 19, TypeScript, Tailwind CSS 4, Framer Motion |
| Backend | FastAPI, Pydantic, Uvicorn |
| AI | Ollama (local LLM inference) |
| TTS | Web Speech API (browser-native) |
