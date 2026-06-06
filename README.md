# Moviebee

A movie discovery and review platform. Browse movies via TMDB, write reviews, and share ratings. Built with a microservices architecture.

**Live:** [app.moviebee.mfrakhman.web.id](https://app.moviebee.mfrakhman.web.id) &nbsp;·&nbsp; **API:** [moviebee.mfrakhman.web.id](https://moviebee.mfrakhman.web.id)

**Repos:** [moviebee-web](https://github.com/mfrakhman/moviebee-web) &nbsp;·&nbsp; [auth-moviebee](https://github.com/mfrakhman/auth-moviebee) &nbsp;·&nbsp; [gateway-moviebee](https://github.com/mfrakhman/gateway-moviebee) &nbsp;·&nbsp; [movie-moviebee](https://github.com/mfrakhman/movie-moviebee)

---

## Architecture

```
Client (Vue 3 SPA — moviebee-web)
  │
  ▼
[ gateway-moviebee ]   ← NestJS, port 8000
  │   JWT validation (HS256), injects x-user-id + x-user-email headers
  │
  ├── /api/auth/*   → auth-moviebee:3000   (public, no JWT)
  └── /api/movies/* → movie-moviebee:3000  (protected, JWT required)

[ Database ]
  └── Neon cloud PostgreSQL (per-service schemas)
```

---

## Services

### `gateway-moviebee` — API Gateway (port 8000)
- NestJS with `http-proxy-middleware`
- Validates JWT on protected routes, then injects `x-user-id` and `x-user-email` headers before forwarding
- Routes: `api/auth*` (public) → auth service, `api/movies*` (protected) → movie service
- Env: `JWT_SECRET`, `AUTH_SERVICE_URL` (default: `http://auth-moviebee:3000`), `MOVIE_SERVICE_URL` (default: `http://movie-moviebee:3000`)

### `auth-moviebee` — Auth Service (port 3000)
- Email/password login (bcrypt, 12 rounds) and Google SSO (GIS ID-token flow)
- Issues HS256 JWT, 7-day expiry, single access token (no refresh token in v1)
- Prisma 5 + Neon PostgreSQL
- Endpoints:
  - `POST /api/auth/register` — `{ email, password, displayName? }` → `{ accessToken, user }`
  - `POST /api/auth/login` — `{ email, password }` → `{ accessToken, user }`
  - `POST /api/auth/google` — `{ idToken }` → `{ accessToken, user }`
  - `GET /api/auth/me` — Bearer JWT → `{ user }`
- Env: `DATABASE_URL`, `JWT_SECRET`, `GOOGLE_CLIENT_ID`

### `movie-moviebee` — Movie Service (port 3000) ✅ Built
- TMDB API proxy + review CRUD + rating aggregation
- Identity comes from gateway headers (`x-user-id`, `x-user-email`) — no JWT logic here
- Prisma 5 + Neon PostgreSQL (separate DB/schema from auth)
- Endpoints:
  - `GET /movies/trending?window=week|day`
  - `GET /movies/now-playing?page=`
  - `GET /movies/top-rated?page=`
  - `GET /movies/search?q=&page=`
  - `GET /movies/genres`
  - `GET /movies/genre/:genreId?page=`
  - `GET /movies/:tmdbId` — TMDB details + local stats (`localStats.averageRating`, `localStats.reviewCount`)
  - `GET /movies/:tmdbId/reviews` — all reviews for a movie
  - `GET /movies/:tmdbId/reviews/stats` — `{ averageRating, reviewCount }`
  - `GET /movies/:tmdbId/reviews/mine` — current user's review
  - `POST /movies/:tmdbId/reviews` — upsert review `{ rating: 1-10, comment? }`
  - `PUT /movies/:tmdbId/reviews` — update review
  - `DELETE /movies/:tmdbId/reviews` — delete own review
  - `GET /movies/reviews/mine` — all reviews by current user
- Env: `DATABASE_URL`, `TMDB_API_KEY`, `PORT` (default 3000)

### `moviebee-web` — Vue 3 Frontend ✅ Built
- Vue 3 + Vite + TypeScript + Pinia + vue-router + axios
- Dark cinema theme (CSS variables: `--bg`, `--surface`, `--card`, `--accent` amber `#f59e0b`)
- Auth: login, register, Google SSO (GIS), JWT stored in localStorage, auto-logout on 401
- Pages:
  - `/` — Home (trending / now playing / top rated tabs)
  - `/search?q=` — Search results with pagination
  - `/movie/:tmdbId` — Detail page (backdrop, cast, trailer, review form, community reviews)
  - `/my-reviews` — All reviews by the logged-in user
  - `/login`, `/register` — Auth pages
- Stores: `auth`, `movies`, `reviews`
- API layer: `src/api/http.ts` (axios + JWT interceptor), `src/api/movies.ts`
- Env: `VITE_API_BASE` (gateway URL), `VITE_GOOGLE_CLIENT_ID`

---

## Database Schemas

### auth-moviebee (Prisma)
```prisma
model User {
  id           String   @id @default(uuid())
  email        String   @unique
  passwordHash String?
  googleSub    String?  @unique
  displayName  String?
  avatarUrl    String?
  createdAt    DateTime @default(now())
  updatedAt    DateTime @updatedAt
}
```

### movie-moviebee (Prisma)
```prisma
model Review {
  id        String   @id @default(uuid())
  tmdbId    Int
  userId    String
  userEmail String
  rating    Int      // 1–10
  comment   String?
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  @@unique([tmdbId, userId])
}
```

---

## Infrastructure

### Production
- **Frontend:** Vercel — `https://app.moviebee.mfrakhman.web.id`
- **API:** Tencent Cloud VPS (Ubuntu) behind nginx — `https://moviebee.mfrakhman.web.id`
- **Containers:** Docker, images pulled from GHCR
- **SSL:** Let's Encrypt via Certbot

#### CI/CD
Each service has its own GitHub repo with a `.github/workflows/ci-cd.yml`. On every push to the default branch: build Docker image → push to GHCR → SSH into VPS → `docker compose pull + up`.

| Service | Repo | GHCR Image |
|---|---|---|
| `gateway-moviebee` | [mfrakhman/gateway-moviebee](https://github.com/mfrakhman/gateway-moviebee) | `ghcr.io/mfrakhman/gateway-moviebee:latest` |
| `auth-moviebee` | [mfrakhman/auth-moviebee](https://github.com/mfrakhman/auth-moviebee) | `ghcr.io/mfrakhman/auth-moviebee:latest` |
| `movie-moviebee` | [mfrakhman/movie-moviebee](https://github.com/mfrakhman/movie-moviebee) | `ghcr.io/mfrakhman/movie-moviebee:latest` |
| `moviebee-web` | [mfrakhman/moviebee-web](https://github.com/mfrakhman/moviebee-web) | — |

### Local Dev — Docker Compose (`/infra/docker-compose.yml`)
Runs gateway + auth + movie services. No local Postgres — uses Neon cloud.

```bash
cd infra
docker compose up --build
```

### Required `.env` files

**`gateway-moviebee/.env`**
```
JWT_SECRET=your_shared_secret
AUTH_SERVICE_URL=http://auth-moviebee:3000
MOVIE_SERVICE_URL=http://movie-moviebee:3000
PORT=8000
```

**`auth-moviebee/.env`**
```
DATABASE_URL=postgresql://...
JWT_SECRET=your_shared_secret   # must match gateway
GOOGLE_CLIENT_ID=your_google_client_id
PORT=3000
```

**`movie-moviebee/.env`**
```
DATABASE_URL=postgresql://...   # separate DB from auth
TMDB_API_KEY=your_tmdb_api_key
PORT=3000
```

**`moviebee-web/.env`**
```
VITE_API_BASE=http://localhost:8000
VITE_GOOGLE_CLIENT_ID=your_google_client_id
```

### Frontend Dev (standalone)
```bash
cd moviebee-web
npm install
npm run dev
```

### Movie service DB migration
```bash
cd movie-moviebee
npx prisma migrate dev --name init
```

---

## Tech Stack

| Layer | Choice |
|---|---|
| Gateway | NestJS + http-proxy-middleware |
| Services | NestJS + Prisma 5 |
| Database | PostgreSQL (Neon cloud) |
| Frontend | Vue 3 + Vite + Pinia + vue-router |
| Auth provider | Google Identity Services (GIS ID-token) |
| Movie data | TMDB API |
| Containerisation | Docker Compose |

---

## Health Check

`GET https://moviebee.mfrakhman.web.id/` returns the status of all backend services:

```json
{
  "status": "ok",
  "services": {
    "auth": { "status": "up" },
    "movie": { "status": "up" }
  }
}
```

`status` is `"degraded"` if any service is unreachable.
