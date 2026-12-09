# Jam Room

A shared listening-room app with separate `backend/` and `frontend/` folders. It is not affiliated with Spotify.

## Run locally

Requirements: Node.js 20+, MongoDB, and Redis.

1. Copy `backend/.env.example` to `backend/.env`. Set `MONGO_URI`, `REDIS_URL`, a private `JWT_SECRET`, and `ADMIN_EMAILS`.
2. Optionally add your Jamendo API client ID as `JAMENDO_CLIENT_ID` to enable external licensed track search. Five original 36-second JamRoom demo tracks work without it.
3. In one terminal: `cd backend; npm install; npm run seed; npm run dev`
4. In another: `cd frontend; npm install; npm run dev`

## Deploy from this ZIP without Git commits (Railway + Vercel)

1. Fix/check MongoDB first: the current `MONGO_URI` recently failed DNS SRV lookup with `ETIMEOUT`. Use a reachable Atlas URI and allow your backend host in Atlas Network Access. Create a Redis service and copy its TLS URL.
2. In PowerShell, prepare the backend on Railway: `cd D:\spotify_jam\Spotify_jam\backend`, `npm install -g @railway/cli`, `railway login`, `railway init`.
3. Before deploying, open Railway project Variables and add `MONGO_URI`, `REDIS_URL`, a strong newly generated `JWT_SECRET`, and `ADMIN_EMAILS=your-admin-email`. Add `JAMENDO_CLIENT_ID` only if you have one. Then run `railway up`; set the service start command to `npm start` if it is not detected. Railway supplies `PORT`.
4. Generate a Railway public domain from the service's Networking settings. With the backend service linked, run `railway run npm run seed` from `backend/` once. This writes five track records to MongoDB; the WAV assets generate locally and when the backend starts.
5. Deploy the frontend folder using Vercel CLI: `cd ..\frontend`, `npm install -g vercel`, `vercel login`, then `vercel`. In Vercel Project Settings > Environment Variables, set `VITE_API_URL` to the Railway backend origin (no trailing slash), then run `vercel --prod`.
6. Copy the production Vercel domain. Set Railway `CLIENT_URL` and `CLIENT_ORIGINS` to that exact `https://...vercel.app` origin, then redeploy the backend. Rebuild the frontend after any Vite environment-variable changes.
7. Sign up with an email listed in `ADMIN_EMAILS` (or log in if it already exists), create a room, and copy the invite. JamRoom builds the invite using `VITE_PUBLIC_APP_URL` or, if unset, the current deployed website origin—so it won't share `localhost` after deployment.

For dashboard-based deployment instead, Render can host the Node backend and Vercel the Vite frontend with the same variables; Render needs root `backend`, `npm install`/`npm start`, and WebSocket support. Uploaded files are ephemeral on many hosts; use persistent storage before relying on user uploads. Both services should use HTTPS.

## Features

Private/public rooms, creator-as-Host and joiner-as-Listener roles, Admin account promotion via `ADMIN_EMAILS`, host transfer/resignation, DJ assignment, host succession to the longest-present DJ or Listener, synchronized in-tab audio, shared queue, skip votes, chat/reactions, Jamendo search when configured, and five original generated demo tracks. Host/Admin moderation and licensed user audio uploads are included.

Jamendo search needs a client ID from its developer portal. Its API docs provide the `audio` stream and music tags; the API terms require artist/provider attribution and direct track-page links. Respect each track's specific licence and do not use the default API terms for commercial deployment without the necessary permission. See [MUSIC.md](MUSIC.md).
