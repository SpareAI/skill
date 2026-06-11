---
name: spareapi
description: "Call any web API through ONE key — social scraping (X, Reddit, TikTok, Xiaohongshu, Douyin, Bilibili, YouTube), AI generation, search, finance, news. Routed to a real logged-in browser so you reach walled/personalized data datacenter scrapers can't. Pay per call, no per-API signup."
argument-hint: "get a key, call an api, top up, list services, set up mcp"
user-invocable: true
allowed-tools: Bash, Read, Write, WebFetch
metadata:
  spareapi:
    version: 0.3.0
    homepage: https://spareapi.com
    hosts:
      gateway: https://api.spareapi.ai      # where API calls go
      account: https://api.bnbot.ai         # keys + top-up
      mcp: https://spareapi.com/api/mcp     # MCP endpoint
    os: [darwin, linux, windows]
    requires:
      bins: [curl]
---

# SpareAPI — one key, any web API

SpareAPI is a gateway for the agentic web: one key calls 39+ services. Requests
that need a logged-in session (X/Reddit/TikTok/Xiaohongshu/Douyin/Bilibili/
YouTube/LinkedIn, AI web tools) are executed in a **real operator Chrome**, so
you get walled, personalized, full-media results datacenter scrapers miss.
Billing is **fail-closed per call** against your key's USD balance.

## STEP 0 — Get a key

Check for a saved key first:

```bash
cat ~/.spareapi/key 2>/dev/null
```

If there's none, mint one instantly — **no signup, no login**. The `earlybird`
promo grants **$1 of free credit** so the new key can call right away:

```bash
mkdir -p ~/.spareapi
curl -s -X POST https://api.bnbot.ai/api/v1/spareapi/anon-key \
  -H "Content-Type: application/json" \
  -d '{"invite_code":"earlybird"}' \
  | tee ~/.spareapi/key.json
# extract + save the raw key:
python3 -c "import json;print(json.load(open('$HOME/.spareapi/key.json'))['api_key'])" \
  > ~/.spareapi/key
echo "Saved key to ~/.spareapi/key"
```

(Or the user can paste a key from https://spareapi.com/console?s=keys — created
keys live on a real account they can top up and reveal there.)

## STEP 1 — Top up (optional — your earlybird key already has $1)

Calls are fail-closed (a $0 key is rejected), so top up when the welcome credit runs low.

```bash
KEY=$(cat ~/.spareapi/key)
curl -s -X POST https://api.bnbot.ai/api/v1/spareapi/anon-top-up \
  -H "Content-Type: application/json" \
  -d "{\"api_key\":\"$KEY\",\"amount_usd\":10,\"success_url\":\"https://spareapi.com/try?checkout=success\",\"cancel_url\":\"https://spareapi.com/try\"}"
```

Open the returned `checkout_url` to pay via Stripe. Most calls cost ~$0.003.

## STEP 2 — Call any API

Pattern: `GET https://api.spareapi.ai/{platform}/{action}?{params}` with
`Authorization: Bearer <key>`. Examples:

```bash
KEY=$(cat ~/.spareapi/key)
# X (Twitter) search — real logged-in session
curl "https://api.spareapi.ai/x/search?q=OpenAI" -H "Authorization: Bearer $KEY"
# Reddit hot posts
curl "https://api.spareapi.ai/reddit/popular-posts?limit=5" -H "Authorization: Bearer $KEY"
# Bilibili search
curl "https://api.spareapi.ai/bilibili/search?query=AI" -H "Authorization: Bearer $KEY"
# HackerNews (free public read)
curl "https://api.spareapi.ai/hackernews/top" -H "Authorization: Bearer $KEY"
# AI chat — OpenAI-compatible
curl -X POST "https://api.spareapi.ai/v1/chat/completions" -H "Authorization: Bearer $KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"gpt-5","messages":[{"role":"user","content":"hi"}]}'
```

Detail endpoints need a real id (`/x/user-tweets?username=…`,
`/youtube/video-details?id=…`, `/bilibili/video?bvid=…`). 503 = no operator
online for that skill yet; retry shortly.

## Voice — speech-to-text & text-to-speech

Metered against the same key (ASR by audio duration, TTS by characters; the
exact cost comes back on every response).

```bash
KEY=$(cat ~/.spareapi/key)
# TTS: text → mp3 (providers: edge=free / elevenlabs / cosyvoice)
curl -X POST "https://api.spareapi.ai/tts/synthesize" -H "Authorization: Bearer $KEY" \
  -H "Content-Type: application/json" \
  -d '{"text":"Hello from SpareAPI","prefer_provider":"edge"}' -o out.mp3
# ASR: ① get an upload URL  ② PUT the audio  ③ transcribe
UP=$(curl -s -X POST "https://api.spareapi.ai/media/presigned-url" -H "Authorization: Bearer $KEY" \
  -H "Content-Type: application/json" \
  -d '{"filename":"a.wav","content_type":"audio/wav","purpose":"asr","use_direct_endpoint":true}')
curl -X PUT "$(echo "$UP" | python3 -c 'import sys,json;print(json.load(sys.stdin)["upload_url"])')" \
  -H "Content-Type: audio/wav" --data-binary @a.wav
curl -X POST "https://api.spareapi.ai/asr/transcribe" -H "Authorization: Bearer $KEY" \
  -H "Content-Type: application/json" \
  -d "{\"file_key\":\"$(echo "$UP" | python3 -c 'import sys,json;print(json.load(sys.stdin)["file_key"])')\"}"
```

## Discover what's callable

- Browse the catalog: https://spareapi.com/discover (39 services) — each shows
  the exact `/{platform}/{action}` path + params.
- Try interactively (auto-filled key + examples): https://spareapi.com/capabilities

## MCP (recommended for coding agents)

Point any MCP client (Claude Code, Cursor, Claude Desktop, VS Code) at:

```json
{
  "mcpServers": {
    "spareapi": { "url": "https://spareapi.com/api/mcp?apikey=YOUR_KEY" }
  }
}
```

Every marketplace endpoint shows up as a tool named `service.endpoint`
(e.g. `x.search`, `reddit.popular_posts`). `tools/call` runs the real request
and bills your key — same gateway, no extra setup.

## Earn back

- **Refer**: share `https://spareapi.com/r/{your_code}` (Console → Referral); you
  earn 10% USD on everyone you refer, forever.
- **Tweet for $1**: Console → Referral → post the suggested tweet, paste the URL,
  get $1 once.
