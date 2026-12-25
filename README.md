# Relay Agent

## Before you deploy: add the missing files
These were not in the upload, and the app cannot build without them:
- `src/` (including `src/main.tsx`)
- `server/agent.ts`
- `server/tools.ts`

In `server/agent.ts` and `server/tools.ts`, end every relative import with `.js`
(`'./tools.ts'` or `'./tools'` becomes `'./tools.js'`). Without this, the Vercel function can crash at runtime.

## Run locally (Node 22)
1. `npm install`
2. Copy `.env.example` to `.env` and set `GEMINI_API_KEY`
3. `npm run dev`, then check types with `npm run lint`

## Deploy to Vercel
1. Push this folder to GitHub (commit the `package-lock.json` that `npm install` creates).
2. In Vercel, import the repository.
3. Add `GEMINI_API_KEY` under Environment Variables, then deploy.

`/api/agent/run` has no login or rate limit, so anyone with the URL can use your Gemini quota.
