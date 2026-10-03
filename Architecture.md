# Architecture

**Approach A:** Python, hand-written agent loop. One Python process in Docker.

- **Bot:** `python-telegram-bot` with **polling** (no open ports).
- **API + mini app:** FastAPI serving a Leaflet + OpenStreetMap map page.
- **DB:** SQLite via SQLAlchemy (swap to Postgres when public).
- **LLM:** LiteLLM with your **own API key** (Claude / OpenAI) or local **Ollama**. Cheap model for extraction, stronger model for planning.
- **Background jobs:** asyncio tasks (no queue in v1).

```
Telegram ──polling──▶ Bot
                       │
         ┌─────────────┼──────────────┐
         ▼             ▼              ▼
  Ingest workflow  Planner agent   FastAPI ──▶ Mini app (map)
         │             │              │
         └──────▶ SQLite (SQLAlchemy) ◀┘
                       ▲
            geo helpers · LLM client (LiteLLM)
```

## Modules

| Module | Type | Job |
|---|---|---|
| `bot/` | Code | Commands, link + mention detection, vote buttons |
| `ingest/` | **Workflow** | Link → content → places → geocode → dedupe |
| `geo/` | Code | Google Places (fallback OSM), travel estimates, Maps links |
| `planner/` | **Agent** | Tool loop that builds, checks and fixes the plan |
| `web/` | Code | JSON API, Telegram `initData` auth, mini app |
| `db/`, `llm/` | Code | Models, queries, LLM wrapper |

**Rule:** every file stays under 200 lines.

## Data model

| Table | Key fields |
|---|---|
| `Trip` | chat_id, city, start/end date, hotel_place_id |
| `Source` | trip_id, url, platform, caption, transcript, status, added_by |
| `Place` | trip_id, name, category, lat/lng, address, opening_hours, video_note, confidence |
| `PlaceSource` | place ↔ source (many-to-many) |
| `Vote` | place_id, tg_user_id, value (must/maybe/skip) |
| `Itinerary` | trip_id, version, created_at |
| `ItineraryItem` | itinerary_id, day, order, place_id, start/end, travel_minutes |
| `AgentTrace` | itinerary_id, step, tool, input, output, tokens |

## Map (mini app)

- Pins coloured by vote. Day tabs show each day's route in order.
- **Open in Google Maps** on every place. A directions link per day.
- Checks Telegram's signed `initData`, so only chat members see the trip.

## Errors and cost

- Per-link status: `pending → caption → video → done / failed`. Retryable.
- Every failure tells the user the next step. The bot is never silent.
- Nominatim limit: 1 req/s. LLM retries with backoff.
- **Cost guard:** max agent rounds + daily LLM call cap per trip.
