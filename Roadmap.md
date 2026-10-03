# Roadmap

About 10 hrs/week. Track progress on the GitHub **Milestones** and **Issues** tabs.

| Week | Milestone | Done when |
|---|---|---|
| 0 | M0 Interviews + setup | 3 friend interviews, bot answers `/start`, CI runs |
| 1–2 | M1 Save from captions | Link → places saved → votes work |
| 3 | **M2 Planner agent** 🎯 demo | `/plan` returns a valid itinerary + Maps links |
| 4 | M3 Mini app map | Pins and day routes inside Telegram |
| 5 | M4 Video add-on + fallback | Links with no caption info still find places |
| 6 | M5 Evals + launch | Eval results, demo video, README, self-host guide |
| Later | M6 Flights & hotels | See below |

## M6 – Flights & hotels

- **Purpose:** a general view of rates. Booking happens on Booking.com / Trip.com / Agoda.
- **Data:** SerpApi Google Hotels + Google Flights. Without a key, the bot sends search links.
- **Why not direct APIs:** Booking.com Demand API needs an affiliate contract. Expedia Rapid needs a company. Amadeus self-service shut down (17 Jul 2026).
- **Stay modes:** "near our places" or "budget-friendly".
- **Commands:** `/flights SIN 12-15 Dec`, `/stay`.
- **New tools:** `search_flights`, `search_hotels`, `suggest_stay_area`.

## v2 ideas

Gap-filling researcher · group negotiation · live re-planning · public bot with affiliate links · OR-Tools solver · LangGraph port.

## Risks

| Risk | Mitigation |
|---|---|
| IG blocks scraping | Caption → forward-video fallback |
| Patchy opening hours | Unknown = warning. Google Places when key set |
| LLM cost | Cost guard, cheap extraction model |
| Video add-on ToS | Off by default, user opts in |
| Bot reads group chat | Store only links/places, `/forget`, clear notice |
