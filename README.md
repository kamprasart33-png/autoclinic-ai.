# Auto AI Agent — Automotive Troubleshooting App (MVP)

This is a production-ready starter you can deploy **free** on Vercel (frontend+API) or split the API to Render/Railway if you need long-running background tasks.

## Features
- Chat-style assistant for automotive troubleshooting
- Built-in rule engine (no API key required)
- Optional LLM boost with `OPENAI_API_KEY`
- API endpoint: `POST /api/triage` returns step-by-step checks and likely causes
- Easy to extend with OBD-II (BLE/ELM327) adapters (placeholder included)

## Quick Start (local)
```bash
npm i
npm run dev
```
Open http://localhost:3000

Set an LLM key (optional) in `.env.local`:
```
OPENAI_API_KEY=sk-...
MODEL=gpt-4o-mini
```

## Deploy free
**Vercel (best for Next.js)**
1. Push this folder to GitHub.
2. Go to vercel.com → New Project → Import from GitHub → Framework = Next.js.
3. Add Environment Variables (optional): `OPENAI_API_KEY`, `MODEL`.
4. Deploy.

**Alternatives**  
- **Netlify** (Next supported) for static+SSR.  
- **Render/Railway** for a separate Node API if needed.  
- **Supabase** (free Postgres & Auth) if you add users/history.

## Monetize later
- Add Stripe Checkout/Customer Portal (link-only) to sell subscriptions.
- Lock advanced features (OBD live data, pro diagnostics) behind auth.
- Offer white-label plans for shops.

## Project structure
```
app/
  page.jsx                # UI
  api/
    triage/route.js       # POST endpoint
lib/
  engine.js               # rule-based troubleshooting
  prompts.js              # LLM system prompts
  obd/
    placeholder.js        # where live PID readers would go
public/
  icon.png
```

## License
MIT — use commercially.
