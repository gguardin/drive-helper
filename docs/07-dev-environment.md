# 07 — Requirements to Run (Dev Environment)

## Accounts you need before coding

| Account | Purpose | Notes |
|---|---|---|
| Google account (owner) | Owns everything | Enable 2FA with security keys **now** |
| GCP project `drive-helper-dev` | Dev OAuth client, Drive API | Consent screen in *testing* mode; add your test Google accounts as test users (max 100) |
| GCP project `drive-helper-prod` | Production, the one that gets verified | Create early; touch its consent screen only when finalizing |
| Stripe (test mode) | Billing dev | Live mode only at launch |
| Domain + Search Console | OAuth brand verification | Needed before any verification submission |
| GitHub repo (this one) | Code + CI | Branch protection on main; CodeQL + Dependabot on |

## Local toolchain

- Node.js ≥ 20, pnpm (or npm)
- Docker (local Postgres) or `gcloud` + Cloud SQL proxy
- `gcloud` CLI authenticated to the dev project
- Stripe CLI (`stripe listen --forward-to localhost:3000/api/billing/webhook`)

## GCP dev project setup (one-time)

1. Enable APIs: **Google Drive API**, (later: Marketplace SDK on prod).
2. OAuth consent screen: External, *Testing*; app name, support email;
   scopes: `openid`, `email`, `profile`, `https://www.googleapis.com/auth/drive.metadata.readonly`.
3. Credentials → OAuth client ID (Web application):
   redirect URI `http://localhost:3000/api/auth/callback`.
4. Add test users (your accounts + beta testers).

## Environment variables (`.env.local`, never committed)

```
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_REDIRECT_URI=http://localhost:3000/api/auth/callback
SESSION_SECRET=            # 32+ random bytes
DATABASE_URL=postgres://...
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...
STRIPE_PRICE_PRO_MONTHLY=price_...
STRIPE_PRICE_PRO_YEARLY=price_...
EMAIL_API_KEY=             # Postmark/Resend (Phase 1.1)
SENTRY_DSN=                # optional in dev
APP_BASE_URL=http://localhost:3000
```

Production secrets live in **GCP Secret Manager**, injected into Cloud Run —
never in the repo or Docker image.

## Running locally (once scaffolded)

```bash
pnpm install
docker compose up -d db        # local Postgres
pnpm db:migrate
pnpm dev                       # http://localhost:3000
stripe listen --forward-to localhost:3000/api/billing/webhook
```

## Seed/test data strategy

- A dedicated test Google account whose Drive is populated by a seeding
  script (creates a known tree: nested folders, big files, duplicates, a
  public-link file, an orphan) so scan logic has deterministic fixtures.
- Unit tests run against recorded Drive API fixtures (no network);
  one nightly integration test against the real test account.

## CI (GitHub Actions)

- On PR: typecheck, lint, unit tests, CodeQL, `npm audit --audit-level=high`
- On main: build container → deploy to Cloud Run (dev); prod deploys are
  manual (tag-triggered)
- Dependabot weekly — keep this green; CASA asks for your vulnerability
  management process and this *is* it.
