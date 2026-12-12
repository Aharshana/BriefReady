# BriefReady – Round 3

## Features
- Existing Round 2 requirement extraction, quote verification, vague-term detection, decision checklist, editable brief and prioritised questions.
- **Interpretation Forks:** generates alternative meanings for detected vague terms; users select and save the intended interpretation.
- **Client Answer Sheet:** clients' answers can be entered, saved in the browser, copied as a shareable text sheet, or downloaded as JSON.
- **Follow-up Diff & Change Tracking:** compares a revised request against the previous version, records additions/removals and keeps a local revision history.

## Run locally
1. Install Node.js and the Vercel CLI: `npm i -g vercel`
2. In this folder run `npm install` (no third-party packages required) and `vercel dev`.
3. Open the local URL printed by Vercel.

## Enable AI analysis
1. Copy `.env.example` to `.env.local`.
2. Set `OPENAI_API_KEY` to your own API key. Never put the key in frontend JavaScript.
3. Optionally set `OPENAI_MODEL` (default `gpt-4o-mini`).
4. Restart `vercel dev`.

Without the key, the existing rule-based analyser continues to work. AI endpoint failures fall back to local extraction.

## Deploy to Vercel
1. Push this folder to a GitHub repository.
2. In Vercel choose **Add New → Project**, import the repository, and keep the default settings.
3. Add `OPENAI_API_KEY` and optionally `OPENAI_MODEL` under **Project → Settings → Environment Variables**.
4. Deploy.

## Data and sharing notes
Project records and client answers are currently stored in each user's browser `localStorage`. The answer sheet can be copied or exported and sent to a client. This version does **not** provide cross-device cloud accounts or a public client URL. For that, connect a database such as Supabase and add authenticated project/response APIs.
Change history is browser-local. Export project JSON regularly from the existing export controls.
