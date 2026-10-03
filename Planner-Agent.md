# Planner Agent

The agentic part. The LLM **decides its own steps**. Code does the maths and the checking.

**Goal:** a valid day-by-day plan that fits the Must-gos, given dates, hotel, places and votes.

## Tools

| Tool | What it does |
|---|---|
| `list_places` | Saved places with votes and categories |
| `get_place_details` | Hours, address, video notes |
| `estimate_travel(a, b)` | Travel minutes (distance × speed factor in v1) |
| `check_open(place, day, time)` | Open or not |
| `build_days(priorities)` | **Code:** groups places into days by area, orders by distance, fits opening hours |
| `validate(plan)` | **Code:** returns a list of issues |
| `ask_group(question, options)` | Posts a Telegram poll, waits for votes, returns the result |
| `save_plan(plan)` | Saves the final itinerary |

## Validator rules

- All Must-gos included.
- Places open at planned times. Unknown hours = warning, not failure.
- No day over its hours.
- No transfer over 60 min.
- Meals at sensible times.

## Limits

- Max 8 tool rounds.
- Max 2 `ask_group` polls per plan.

## Output

Plan + plain-language trade-offs, e.g. *"Couldn't fit teamLab – closed on your only free afternoon."*

## Tracing

Every step is logged as `AgentTrace` (optional Langfuse).

## Later

Swap `build_days` for an OR-Tools solver and measure the gain.

> **Interview line:** "Workflows where steps are predictable (ingest, geocoding), an agent only where decisions are needed (planning), and the agent knows when to ask the humans."
