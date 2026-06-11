# CreatorAI Studio — setup

## Prerequisites

- Node.js 20+
- PostgreSQL 14+ (local or Docker)
- Optional: [Replicate](https://replicate.com) API token for real image generation

## 1. Install dependencies

```bash
npm install
```

## 2. Configure environment

Copy the example file and edit values:

```bash
cp .env.example .env
```

- Set `DATABASE_URL` to your PostgreSQL connection string.
- Set `JWT_SECRET` to a long random string (at least 16 characters).
- Add `REPLICATE_API_TOKEN` for production-quality images; without it, the app serves labeled placeholder images so the UI still works.

## 3. Database schema

Apply migrations:

```bash
npx prisma migrate deploy
```

For local development you can instead run:

```bash
npx prisma db push
```

## 4. Run the app

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). Sign up, then open **Dashboard** to generate logos and thumbnails.

## 5. Docker (app + PostgreSQL)

From the project root:

```bash
docker compose up --build
```

The app listens on port **3000**. Override secrets with a root `.env` file or shell environment (for example `JWT_SECRET` and `REPLICATE_API_TOKEN`).

The production image runs `prisma migrate deploy` on container start (after Postgres is healthy), then starts the Next.js standalone server. Local `npm install` still runs `prisma generate` via `postinstall`; the Docker build uses `npm ci --ignore-scripts` in the dependency stage so the schema is present before generate runs in the builder.

## API summary

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/auth/signup` | Body: `{ email, password }` — returns JWT and sets cookie |
| POST | `/api/auth/login` | Body: `{ email, password }` |
| POST | `/api/auth/logout` | Clears auth cookie |
| POST | `/api/generate/logo` | Bearer token + `{ prompt, style?, variants? }` |
| POST | `/api/generate/thumbnail` | Same shape |
| GET | `/api/history` | Bearer token; optional `?limit=&offset=` |
| GET | `/api/usage` | Bearer token — daily quota |

Send `Authorization: Bearer <token>` (the dashboard stores the token after login).

## Production notes

- Use a strong `JWT_SECRET` and HTTPS so cookies stay secure (`secure` flag is enabled when `NODE_ENV=production`).
- Scale horizontally with multiple Node instances; keep **one** PostgreSQL and rely on stateless JWT auth.
- Tune `FREE_TIER_DAILY_LIMIT` / `PAID_TIER_DAILY_LIMIT` via environment variables.
