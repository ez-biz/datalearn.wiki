# Getting Started

Set up Data Learn locally in five minutes.

## Prerequisites

- **Node.js 20+** (Next 16 needs it)
- **PostgreSQL** running locally — easiest is Postgres.app on macOS, or `docker run -d -p 5432:5432 -e POSTGRES_PASSWORD=postgres postgres:16` elsewhere
- A **GitHub OAuth app** and **Google OAuth client** if you want to sign in (skip if you only want to read content as a guest — though the editor needs auth)

## Clone + install

```bash
git clone https://github.com/ez-biz/datalearn.git
cd datalearn
npm install                  # also runs `prisma generate` via postinstall
```

## Database

```bash
createdb datalearn           # or use the docker container above
cp env.example .env
```

Open `.env` and fill in:

```
DATABASE_URL="postgresql://<user>@localhost:5432/datalearn"
AUTH_SECRET="$(openssl rand -base64 32)"
AUTH_GITHUB_ID="..."         # from github.com → Settings → Developer settings → OAuth Apps
AUTH_GITHUB_SECRET="..."
AUTH_GOOGLE_ID="..."         # from console.cloud.google.com → Credentials
AUTH_GOOGLE_SECRET="..."
```

OAuth callback URLs to register:
- `http://localhost:3000/api/auth/callback/github`
- `http://localhost:3000/api/auth/callback/google`

## Migrate + seed

```bash
npx prisma migrate dev       # applies all migrations, regenerates client
npx tsx prisma/seed.ts       # seeds 1 topic, 3 articles, ~25 problems across 3 schemas
```

## Run

```bash
npm run dev                  # http://localhost:3000
```

## Promote yourself to admin

Sign in once with GitHub or Google to create your `User` row, then in psql:

```bash
psql "postgresql://<user>@localhost:5432/datalearn" \
  -c "UPDATE \"User\" SET role='ADMIN' WHERE email='you@example.com';"
```

Reload — the navbar now shows **Admin** and **My articles**, and `/admin/*` is reachable.

## Run the test suite

```bash
npm run build                # next build --webpack (Turbopack hits a panic on this code shape)
npm run test:e2e             # Playwright, ~2 seconds, 30 tests
npm run test:e2e:ui          # UI mode
```

CI runs the same suite on every PR (see `.github/workflows/test.yml`).

## When schema changes

After pulling changes that include a new migration:

```bash
npx prisma migrate deploy
npx prisma generate
# restart `npm run dev` — the running process holds the old client
```

## Common pitfalls

- **Auth.js "UntrustedHost"** when running on a non-default port → set `AUTH_TRUST_HOST=true` in `.env`.
- **`/practice` 500s** after schema changes → restart dev so it picks up the regenerated Prisma client.
- **`postgres` role doesn't exist** when running `prisma migrate` → use your local username in `DATABASE_URL` (e.g. `postgresql://anchitgupta@localhost:5432/datalearn`).
