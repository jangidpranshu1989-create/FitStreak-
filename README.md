# FitStreak

**Your voice. Your health.** A mobile-first fitness and nutrition web app (PWA) with an AI coach. Log meals and workouts by chatting or by scanning a photo, keep a daily streak, and install it on your phone's home screen.

## Features

- **AI coach chat.** `/api/chat` answers questions and logs entries using Groq models, with optional web search through Tavily.
- **Food scan.** `/api/scan` sends a meal photo to a Groq vision model and returns the items and their nutrition.
- **Streaks and progress.** Daily goals and streaks, synced to your account.
- **Accounts.** Supabase Auth on the client (`auth.js`). The server verifies the Supabase token on every request.
- **Free and Pro plans.** Daily AI limits for each plan, with UPI payment and manual approval (`/api/pay`, `/api/status`).
- **Installable PWA.** Web app manifest and a service worker for offline loading, with light and dark themes.

## Tech stack

- Frontend: a single `index.html` with vanilla JavaScript and CSS, `pwa.js`, `sw.js`
- Backend: Python `http.server` (`server.py`) with PostgreSQL (`psycopg2`)
- AI: Groq (chat and vision), Tavily (search)
- Auth: Supabase
- Hosting: Vercel for the frontend (`vercel.json` proxies `/api/*` to the backend), Render for the backend

## API

| Endpoint | Purpose |
| --- | --- |
| `GET /api/health` | Health check |
| `POST /api/chat` | AI coach conversation |
| `POST /api/scan` | Analyse a meal photo |
| `GET /api/get_data`, `POST /api/save_data` | Load and save the user's data |
| `POST /api/pay`, `GET /api/status` | Pro upgrade and plan status |
| `POST /api/recover`, `POST /api/migrate` | Account recovery and data migration |

## Run locally

```bash
git clone https://github.com/jangidpranshu1989-create/FitStreak-.git
cd FitStreak-
pip install -r requirements.txt
cat > .env <<'ENV'
DATABASE_URL=postgres://...
SUPABASE_URL=https://xxxx.supabase.co
SUPABASE_ANON_KEY=...
GROQ_API_KEY=...
TAVILY_API_KEY=...        # optional
ADMIN_KEY=...             # for approving payments
FREE_PER_DAY=10
PRO_PER_DAY=150
PRICE_INR=199
UPI_ID=...
UPI_NAME=...
ENV
python3 server.py
```

The server loads `.env` automatically and serves the frontend and the API from the same origin.
