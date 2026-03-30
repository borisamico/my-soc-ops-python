# Copilot Workspace Instructions

## Mandatory development checklist
- [ ] `uv run ruff check .`
- [ ] `uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000`
- [ ] `uv run pytest`

## Quick overview
Soc Ops is Social Bingo (FastAPI + Jinja2 + HTMX). Mark five matching squares to win.

## Structure
`app/`: routes, session service, game logic, models, static/css/js, templates/components
`tests/`: API and game logic tests

## Run
`uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000`
`uv run pytest`
`uv run ruff check .`

## Notes
- `GameSession` uses signed cookies (itsdangerous)
- HTMX for partial updates
- Keep changes small and test-backed
