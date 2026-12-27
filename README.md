# FinAlly — AI Trading Workstation

An AI-powered trading terminal: live streaming prices, a simulated $10k portfolio, and an LLM chat assistant that can analyze positions and execute trades. Built by coding agents as the capstone of an agentic AI coding course.

## Status

- Done: market data (GBM simulator, optional Massive API client, price cache, SSE stream) in `backend/app/market/`
- In progress: portfolio/watchlist/chat API, database, frontend, Docker, E2E tests

The full specification is in [planning/PLAN.md](planning/PLAN.md).

## Stack

- Frontend: Next.js static export, TypeScript, Tailwind, Recharts
- Backend: FastAPI (Python, `uv`), SSE, SQLite
- AI: LiteLLM via OpenRouter (Cerebras inference), structured outputs
- Deployment: single Docker container on port 8000

## Backend Development

```bash
cd backend
uv sync --extra dev
uv run pytest
uv run market_data_demo.py   # terminal demo of the price simulator
```

## Environment Variables

Set in `.env` at the project root:

- `OPENROUTER_API_KEY` — for AI chat
- `MASSIVE_API_KEY` — optional; real market data instead of the simulator
- `LLM_MOCK` — optional; `true` for deterministic mock chat responses

## Running (planned)

```bash
./scripts/start.sh   # build and run the container, then open http://localhost:8000
./scripts/stop.sh
```

## License

See [LICENSE](LICENSE).
