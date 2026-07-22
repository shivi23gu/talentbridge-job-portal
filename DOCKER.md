# Running TalentBridge with Docker

## What was added
- `backend/Dockerfile` – runs the Express API on Node 20.
- `frontend/Dockerfile` – builds the React app, then serves the static build with nginx.
- `frontend/nginx.conf` – nginx serves the built React app and proxies `/api/*` and `/uploads/*` to the backend container, so the frontend keeps using its existing relative `axios` calls with no code changes.
- `docker-compose.yml` – wires up three services: `mongo`, `backend`, `frontend`.
- `.dockerignore` files for both services.

## Before you start: rotate your secrets
Your `backend/.env` currently has a real MongoDB Atlas connection string (with password) and a Groq API key committed to it. Treat both as compromised — rotate them in MongoDB Atlas and the Groq console, then put the new values in `backend/.env`. Never commit `.env` to git or bake it into an image (it's already excluded via `.dockerignore`, and compose only injects it at runtime).

## Quick start (local Mongo, no Atlas needed)
By default, `docker-compose.yml` spins up its own MongoDB container and points the backend at it, so it works out of the box:

```bash
docker compose up --build
```

- Frontend: http://localhost:3000
- Backend API: http://localhost:5000/api/health
- Mongo data persists in the `mongo-data` Docker volume.
- Uploaded resumes/files persist in the `uploads-data` Docker volume.

## Using MongoDB Atlas instead of the local container
1. In `backend/.env`, make sure `MONGO_URI` points at your Atlas cluster (with the rotated password).
2. In `docker-compose.yml`, delete the `MONGO_URI: mongodb://mongo:27017/jobportal` line under the `backend` service's `environment:` block. The backend will then pick up `MONGO_URI` from `backend/.env` instead.
3. Optionally remove the `mongo` service and its `depends_on: - mongo` entry if you no longer want the local database running at all.

## Environment variables (backend/.env)
| Variable | Purpose |
|---|---|
| `MONGO_URI` | MongoDB connection string |
| `JWT_SECRET` | Signs auth tokens — use a long random value |
| `GROQ_API_KEY` / `ANTHROPIC_API_KEY` | Used by the AI features in `routes/ai.js` |
| `PORT` | Backend port (defaults to 5000; matches the Dockerfile) |
| `NODE_ENV` | Set to `production` by compose |

## Common commands
```bash
docker compose up --build       # build and start everything
docker compose up -d            # start in background
docker compose logs -f backend  # tail backend logs
docker compose down             # stop and remove containers
docker compose down -v          # also wipe the mongo-data/uploads-data volumes
```

## Notes / things worth checking
- `NODE_ENV=production` makes the backend's CORS config disable cross-origin requests (`origin: false` in `server.js`). This is fine here because nginx proxies `/api` under the same origin as the frontend, so the browser never makes a cross-origin request.
- If you deploy frontend and backend on different domains/ports without the nginx proxy, you'll need to update that CORS setting in `backend/server.js` to allow your actual frontend origin.
- For a real production deployment, put this behind HTTPS (e.g. via a reverse proxy like Caddy/Traefik or a managed load balancer) — the nginx config here only serves plain HTTP.
