# LifeGuide — Personal Life OS

A full-stack life productivity app built with React, TanStack Router, Supabase, and Claude AI.

## Tech Stack
- **Frontend**: React + TypeScript + Tailwind CSS + TanStack Router + Recharts
- **Backend**: Supabase (Auth + Postgres + Edge Functions)
- **AI**: Anthropic Claude (claude-sonnet-4-20250514) via Supabase Edge Function

---

## Setup Guide

### 1. Clone & install
```bash
npm install
```

### 2. Create a Supabase project
Go to https://app.supabase.com and create a new project.

### 3. Run the database migration
In your Supabase dashboard → SQL Editor, paste and run the entire contents of:
```
supabase/migrations/0001_schema.sql
```

### 4. Set environment variables
Copy `.env.example` to `.env`:
```bash
cp .env.example .env
```

Fill in your values from Supabase → Project Settings → API:
```
VITE_SUPABASE_URL=https://YOUR_PROJECT_REF.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=your_anon_key
```

### 5. Add your Anthropic API key as a Supabase secret
In Supabase → Edge Functions → Secrets, add:
```
ANTHROPIC_API_KEY = sk-ant-...
```

Get your key from: https://console.anthropic.com/settings/api-keys

### 6. Deploy the Edge Function
```bash
npx supabase functions deploy coach --project-ref YOUR_PROJECT_REF
```

Or via the Supabase dashboard → Edge Functions → Deploy.

### 7. Run locally
```bash
npm run dev
```

---

## How the AI coach works

The `supabase/functions/coach/index.ts` Edge Function:
1. Receives the user's message + a system prompt pre-loaded with all their real data (life score, tasks, habits, goals, streaks, mood)
2. Calls Anthropic's streaming Messages API
3. Converts Anthropic SSE format → OpenAI-compatible SSE format (what the frontend parser expects)
4. Streams the response back to the frontend token by token

The AI has no generic fallbacks — it only references the user's actual numbers.

---

## Scoring logic

- Each task contributes `pct / 100` to the score (done = 1.0, 60% done = 0.6, not started = 0.0)
- **Life score** = average of all task weights × 100
- **Monthly score** = same, but only tasks created this calendar month
- **Area score** = same, filtered to one life area

---

## Features

| Page | What it does |
|------|-------------|
| Dashboard | Life score, monthly score, completion charts, in-progress tasks, habit quick-toggle |
| Tasks | Full CRUD with subtasks, partial %, priority, due date, goal linking |
| Goals | Goal tracking with live progress sliders |
| Habits | 7-day tracker table with streak counters |
| Focus Timer | Pomodoro timer (25/5/15), persisted session stats |
| Journal | Daily entry with mood selector, AI prompt suggestions |
| Vision Board | Long-term dream cards |
| Weekly Review | Structured reflection + per-area ratings |
| AI Coach | Streaming chat with full life context injected |
| Life Areas | Radar chart + area score cards |
