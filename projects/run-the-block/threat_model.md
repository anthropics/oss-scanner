# Threat model: Run the Block

## What this project does and where untrusted input enters
- Plans running and walking loops in New York City that pass fewer streets with police-reported crashes, from NYC Open Data, and compares each loop with the plain shortest loop of the same length.
- A public FastAPI service (`rtb/api.py`) with no login: `GET /plan` and `POST /plan`, `GET /health`, the public pages in `rtb/public_pages.py` (`/privacy`, `/terms`, `/support`, two `/.well-known/` domain checks), and an MCP connector mounted at `/mcp` (`rtb/mcp_server.py`) that ChatGPT, Claude and Gemini users add as a connector. Treat every request body, query string and MCP tool argument as untrusted.
- A typed request in any language is passed to an LLM (`ai/parse.py`, `ai/explain.py`, `rtb/ai.py`) to read the user's intent and to explain the route. Treat that text, and the model's answer, as untrusted.
- A static web map (`frontend/`, `rtb/static/chat_map.html`, Leaflet 1.9.4 vendored in `rtb/static/vendor/`) renders routes and AI-written text in the browser.
- The data loaders in `scripts/` download public NYC Open Data and OpenStreetMap data and write to a Supabase Postgres (PostGIS) database. They are run by the team, not by the public.

## Components that matter most / least
- Most: the public API and the MCP connector (input handling, resource use per request, anything that could reach the database or the server's environment variables, which hold the database URL and LLM API keys), and the browser pages that render AI-written or user-supplied text.
- Next: the database access rules set by the loaders (`scripts/common.py`: `allow_public_read`, `allow_team_read`, row level security) and the SQL built in `rtb/` and `scripts/`.
- Least: the offline analysis in `sql/` and the one-off scripts in `scripts/` that only the team runs.
- Out of scope: `rtb/static/vendor/` (third-party Leaflet).

## How to exercise it
- `python -m pytest -q` runs the suite on a synthetic street grid (`rtb.data.synthetic_city`) with no database and no internet.
- `uvicorn rtb.api:app` starts the API; without `DATABASE_URL` the planner cannot load real streets, so exercise it through the tests' fake data.

## How you rate severity
- Critical: leaking the database URL, an API key or other server secrets; running code or SQL of the attacker's choice on the server.
- High: reading or changing database rows the public roles are not meant to reach; stored or reflected XSS on the map pages.
- Medium: a request that makes the server use far more memory or time than normal (for example a very long route or a huge input), or prompt injection that makes the AI explanation say something false or harmful to the user.
- Low: anything that needs the team's own `.env` or database credentials first.

## Anything to leave alone
- The route's crash counts are a data-quality matter, not a vulnerability: the project never calls a route safe and says reported data is incomplete.
