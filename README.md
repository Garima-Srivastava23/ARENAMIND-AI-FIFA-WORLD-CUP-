# ArenaMind AI

Production-oriented stadium intelligence platform built with React 19, TypeScript, Vite, Framer Motion, Socket.IO, MongoDB patterns, Firebase bridging, and Gemini.

## Features

- Preserved cinematic FIFA Guardian landing experience
- JWT authentication and Fan, Volunteer, Organizer, and Admin RBAC
- Role-specific dashboards and accessibility control center
- Gemini prompt architecture with 16 specialist modes and resilient fallbacks
- Live crowd, queue, parking, transport, sustainability, alert, and volunteer systems
- Admin control center for users, events, volunteers, reports, AI logs, analytics, alerts, announcements, and health
- Feedback with stars, emoji, voice, text, photo, anonymity, bug reports, suggestions, and satisfaction analytics

## Architecture

Feature-oriented MVC boundaries:
- **Models:** shared TypeScript types and `server/models`
- **Views:** React components in `src`
- **Controllers/services:** `src/lib`, `api`, and `server/controllers`
- **Realtime:** `src/lib/realtimeService.ts` and `server/realtime.ts`

Secrets are never bundled into the browser. Gemini and database writes use server endpoints.

## Installation

```bash
git clone <repository>
cd arenamind-ai
cp .env.example .env
npm install
npm run dev
```

Production validation:

```bash
npm run typecheck
npm run build
npm run lint
```

## Environment variables

See `.env.example`. The UI uses resilient demonstration streams if realtime providers are not configured.

## Vercel deployment

1. Import the repository into Vercel.
2. Add environment variables in Project Settings.
3. Keep framework preset as Vite.
4. Deploy. `vercel.json` provides SPA routing and serverless APIs.

```bash
npx vercel --prod
```

## Render deployment

Use `render.yaml`. Configure secrets in Render. The static client and realtime service deploy separately. Set `VITE_SOCKET_URL` to the realtime service URL before building.

## Documentation

- API: [`docs/API.md`](docs/API.md)
- Deployment: [`docs/DEPLOYMENT.md`](docs/DEPLOYMENT.md)
- Sample fixtures: `sample-data/seed.json`

## Production checklist

- Rotate secrets and restrict CORS
- Configure MongoDB indexes, backups, and IP access
- Configure Firebase security rules
- Enable Vercel/Render observability
- Verify emergency content with venue leadership
- Test keyboard, screen reader, reduced motion, and 200% zoom
- Add retention policies for feedback photos, AI logs, and location data

Emergency guidance never claims to contact emergency services. Predictions are labeled and AI requests are role/context constrained. Add edge rate limiting, upload malware scanning, and organization SSO before high-volume use.
