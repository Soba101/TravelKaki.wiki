# TravelKaki

> *"CoconutSplit settles who paid. TravelKaki settles where we're going."*

TravelKaki is an **open-source (MIT)** Telegram bot for group trips. Friends drop TikTok / IG links into the group chat. TravelKaki extracts the places, saves them, lets the group vote, plans the days with an agent, and shows everything on a map.

## Goals

- Plan one real trip with friends end to end.
- Portfolio piece for AI engineering: a clear **workflow vs agent** split, backed by **evals**.

## The problem

We save reels and send them to each other. Then we sift through them one by one or copy them into notes. Nothing turns that pile into a plan.

## User flow

1. Add `@TravelKakiBot` to the group → `/newtrip Tokyo 12-15 Dec` → optional hotel.
2. Anyone posts a TikTok/IG link → the bot picks it up.
   - Text adds: `@TravelKaki add Ichiran Shibuya`.
   - If privacy mode stays on: `/add <link>`.
3. Bot replies with the places found. Each has **Must-go / Maybe / Skip** buttons.
4. `/plan` → day summaries + **Open map** button + Google Maps route links per day.
5. Other commands: `/places`, `/map`, `/forget`.

## Out of scope (v1)

Expense splitting (use CoconutSplit), bookings, group negotiation, live re-planning, multiple trips per chat, public hosted bot.

## Market check (Oct 2026)

- Reels → itinerary already exists (Mindtrip, Wingman, Roamy/Rhyme). Not the selling point.
- Telegram travel bots are utilities (eSIM, booking, currency).
- Group planners (Wanderlog, TripLinq, TRIPTI.ai) are separate apps, not in the chat.
- **Angle:** an AI trip planner that lives inside the group chat.

## Pages

- [[Architecture]] · [[Ingest Workflow]] · [[Planner Agent]]
- [[Evals and Testing]] · [[Self Hosting]] · [[Roadmap]]
- [[Decisions Log]] · [[Friend Interviews]]
