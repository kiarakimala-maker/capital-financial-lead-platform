# Capital Financial Lead AI Platform (Scaffold)

This repo is a starter for your "every lead in America" radar.

## What it does

- Backend (Node/Express + PostgreSQL)
  - Stores leads
  - Gives daily metrics (similar to OnlineBKManager style counts)
  - AI helpers:
    - Generate ad copy for campaigns
    - Suggest high-intent keywords
    - Score leads 0-100

- Frontend (Next.js)
  - Dashboard with:
    - Daily metrics cards
    - Latest leads table
    - AI Traffic Engine panel (copy + keywords)

## How you actually get "every lead in America"

This scaffold is the control tower. To feed it, you (or your devs) plug in:

- Web forms on your sites (Capital Financial Bundle, credit repair funnels, funding funnels, etc.)
- Lead vendors (bankruptcy, credit, funding, mortgage, biz loan lists) via CSV/API and push into `/api/leads`
- Ad platforms (FB, Google, TikTok, YouTube) that send leads to your backend via webhooks
- Dialer/CRM exports (e.g., GoHighLevel, Close, PhoneBurner) into `/api/leads`

The AI endpoints help you constantly spin up new campaigns and optimise traffic, but **you must respect all privacy and marketing laws (TCPA, CAN-SPAM, etc.)**.

## Quick start (local dev)

1. Start PostgreSQL and create a DB (e.g. `leads_db`).
2. Backend:

   ```bash
   cd backend
   cp .env.example .env   # edit DATABASE_URL + OPENAI_API_KEY
   npm install
   npm run dev
   ```

3. Frontend:

   ```bash
   cd frontend
   cp .env.example .env
   npm install
   npm run dev
   ```

   Frontend will run on port 3000 by default and talk to backend on port 4000.

4. Send a test lead (e.g. via curl or Postman):

   ```bash
   POST http://localhost:4000/api/leads
   {
     "full_name": "Test Lead",
     "email": "test@example.com",
     "phone": "+1-555-123-4567",
     "state": "GA",
     "lead_type": "BK-Discharge",
     "source": "Test-Import",
     "score": 82
   }
   ```

   Refresh the dashboard to see it.

From here your dev team can:
- Add cron jobs or workers to ingest vendor feeds
- Add mapping from different lead sources to a unified schema
- Wire into your credit repair / funding flows