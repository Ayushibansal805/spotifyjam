# Jam Room

A shared listening-room app with separate `backend/` and `frontend/` folders. It is not affiliated with Spotify.

## Run locally

Requirements: Node.js 20+, MongoDB, and Redis.

1. Copy `backend/.env.example` to `backend/.env`. Set `MONGO_URI`, `REDIS_URL`, a private `JWT_SECRET`, and `ADMIN_EMAILS`.
2. Optionally add your Jamendo API client ID as `JAMENDO_CLIENT_ID` to enable external licensed track search. 45 original 36-second synthesized demo tunes across five genres work without it.
3. In one terminal: `cd backend; npm install; npm run seed; npm run dev`
4. In another: `cd frontend; npm install; npm run dev`

## Deploy on Render + Netlify

1. Deploy `backend/` as a Render Web Service with build command `npm install` and start command `npm start`. Add `MONGO_URI`, `REDIS_URL`, `JWT_SECRET`, `ADMIN_EMAILS`, and `CLIENT_URL` in Render's environment settings. Set the Render health check path to `/health/ready`; it returns `503` until both MongoDB and Redis respond.
2. Deploy `frontend/` on Netlify with build command `npm run build` and publish directory `dist`. Set `VITE_API_URL` to the Render backend URL (no trailing slash) and `VITE_PUBLIC_APP_URL` to the public Netlify site URL, then redeploy the frontend.
3. Set backend `CLIENT_URL` and `CLIENT_ORIGINS` to the exact Netlify origin and redeploy the backend. Confirm `https://<render-service>/health/ready` reports both dependencies healthy.
4. Register the email listed in `ADMIN_EMAILS` (or log in if it already exists). Create a room and share its invite link. `ROOM_MAX_MEMBERS` optionally configures the per-room member cap (default 100).

Room invite links use `VITE_PUBLIC_APP_URL` or the current browser origin. Uploads are capped at 20 MB, audio MIME types are checked, and static audio supports HTTP byte ranges for seeking. For Render, attach a persistent disk mounted at `/var/data` and set backend `AUDIO_UPLOAD_DIR=/var/data/uploads`; without persistent storage uploaded audio is lost on restart. Object storage (such as S3/R2) is not wired in yet. Use HTTPS for both services.

## Features

Private/public rooms, creator-as-Host and joiner-as-Listener roles, Admin account promotion via `ADMIN_EMAILS`, host transfer/resignation, DJ assignment, host succession to the longest-present DJ or Listener, synchronized in-tab audio, shared queue, skip votes, chat/reactions, Jamendo search when configured, and 45 original generated demo tracks across five genres. Host/Admin moderation and licensed user audio uploads are included. Backend reliability includes liveness/readiness probes, request IDs, HTTP rate-limit headers, JSON request logs, graceful shutdown, and configurable room capacity.

## Operations

- `GET /health` is a liveness check for the running process. Configure platform uptime monitoring against it.
- `GET /health/ready` checks MongoDB and Redis and returns `503` if either is unavailable. Use this as the Render health check.
- Each HTTP response includes `X-Request-Id`; API errors echo it, and structured request/error logs include the same ID for log lookup.
- HTTP API responses include `RateLimit-Limit`, `RateLimit-Remaining`, and `RateLimit-Reset` headers.
- `SIGTERM`/`SIGINT` stops new connections, clears playback timers, closes Socket.IO, then closes Redis and MongoDB. Room reconnects rejoin and receive the latest server snapshot.

Jamendo search needs a client ID from its developer portal. Its API docs provide the `audio` stream and music tags; the API terms require artist/provider attribution and direct track-page links. Respect each track's specific licence and do not use the default API terms for commercial deployment without the necessary permission. See [MUSIC.md](MUSIC.md).
