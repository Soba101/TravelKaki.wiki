# Self Hosting

## How it works

1. Create a bot with **BotFather** → get a token.
2. Put the token in `.env`. The code polls Telegram with it.
3. Each self-hoster makes their own bot.

## Setup

- `docker-compose.yml` + `.env.example`:
  - `TELEGRAM_BOT_TOKEN`
  - LLM key (Claude / OpenAI) or Ollama URL
  - optional Google Places key
  - `VIDEO_FETCH` (off by default)
- `docker compose up -d`

## Group setup

Bots in groups only see commands by default. Turn **privacy mode off** in BotFather (or make the bot admin) so it can see posted links. Otherwise use `/add <link>`.

## Mini app URL

Use a Cloudflare quick tunnel or Tailscale Funnel. **No port forwarding.**

## LLM keys

ChatGPT Plus / Claude Pro subscriptions can't power other apps. You need API keys (pay per use) or a local model via Ollama.

## Privacy

- Stores **only** links, extracted places, votes and plans. All other messages are ignored and never saved.
- `/forget` deletes the trip.
- Stated in the bot's welcome message.
