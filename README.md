# INTERCEPT HQ

A personal, unofficial Project Intercept companion dashboard.

## Current features
- Dark command-centre interface with Overview, Roblox profile, Game activity, Analytics, Alerts and AI Analyst sections.
- Public Roblox username lookup and avatar retrieval through Roblox public APIs.
- Local browser storage for the linked username, notes, activity journal and manual game resource tracker.
- User-defined resource counts with configurable low-stock thresholds and browser alerts when a manual update crosses the threshold.
- Browser notification permission control.
- Project Intercept game link and known Place ID (104009400342433).
- Clear separation between public Roblox data, locally entered records and unavailable private game data.

## Important integration limits
This repository does **not** currently connect to Project Intercept's private game state. Roblox profile lookup does not provide player inventory, ammunition counts, base state or private server data. The Discord screenshot previously supplied only demonstrated player/server join information; it did not establish inventory access. Such data requires an authorised and documented feed from the experience developer or integration provider.

The app does not request Roblox passwords, browser cookies or session tokens. Do not paste account secrets into this repository.

## Run locally
Requires Node.js 20 or newer.

```bash
npm install
npm run dev
```

Build:
```bash
npm run build
npm run preview
```

## Deploy
Import this repository into Vercel and use the default Vite settings:
- Build command: `npm run build`
- Output directory: `dist`

Or enable GitHub Pages after configuring a Pages workflow. Vercel is the simpler deployment for future server-side OAuth callbacks.

## Roblox account linking
The first version uses Roblox's public username lookup endpoint and avatar thumbnail endpoint. It performs a public profile lookup, not OAuth authorisation. A true OAuth connection requires creating an application in Roblox Creator Hub, configuring permitted scopes and an exact callback URL, then implementing a server-side callback/token exchange. Never expose the client secret in frontend code. This can be added once the deployment URL and Roblox app configuration are available.

## Data model
- Public account: looked up live from Roblox when the user enters a username.
- Activity log and notes: stored in the user's browser via localStorage.
- Game inventory and private game state: not available in this version.
