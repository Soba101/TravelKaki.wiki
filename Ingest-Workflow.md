# Ingest Workflow

Fixed steps. **Not an agent** — the steps are predictable, so code runs them in order.

1. **Normalise** the URL. Detect TikTok / IG.
2. **Caption tier:** public metadata (TikTok oEmbed; yt-dlp metadata for IG). The LLM extracts places as JSON: name, category, city, *what happens there in the video*.
3. **Video add-on** (optional, off by default, `VIDEO_FETCH`): download → Whisper transcript (local faster-whisper or API) + ~6 frames read by a vision model → extract again. Self-hoster's own responsibility (platform ToS).
4. **Fallback:** ask the user to forward the video file or type the place name.
5. **Geocode:** Google Places if a key is set, else OSM Nominatim. Low confidence → "Is this right?" prompt.
6. **Dedupe:** same name within 100 m → merge, keep links to all sources.

## Status per link

`pending → caption → video → done / failed`. Every state is retryable.
