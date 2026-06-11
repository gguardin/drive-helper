# 02 — Architecture & Tech Stack

## Guiding constraints

- **Minimize what we store.** Every piece of user Drive metadata we persist
  increases CASA audit surface, privacy-policy complexity, and breach risk.
  Design principle: *scan, aggregate, show, discard.*
- **All Drive access and all entitlement checks happen server-side.** The
  browser never holds Google tokens and never decides whether a user is Pro.
- **Boring, managed infrastructure.** One person must be able to operate this.

## Stack

| Layer | Choice | Why |
|---|---|---|
| App framework | **Next.js (TypeScript)** — UI + API routes in one deployable | One codebase, SSR for the marketing pages, API routes for scan/billing |
| Hosting | **Google Cloud Run** | Scales to zero, HTTPS out of the box, same GCP project as the OAuth client (clean for verification), cheap |
| Database | **Cloud SQL Postgres** (or Firestore if you prefer zero-ops) | Users, subscriptions, scan job state. Tiny instance is fine |
| Job queue | **Cloud Tasks** (or in-process queue for MVP) | Scans of 100k-file drives take minutes; don't do them in a request handler |
| Cache for scan results | **DB table with TTL (24 h), JSONB aggregates** | Re-render reports without re-scanning; auto-purged |
| Auth | **Google OAuth 2.0 (web server flow)**, session = signed httpOnly cookie | Sign-in and Drive access in one consent |
| Payments | **Stripe Checkout + Customer Portal + webhooks** | See doc 03 |
| Email | **Postmark or Resend** | Receipts, scan-complete, weekly digests |
| Errors/monitoring | **Sentry + Cloud Monitoring uptime check** | Required discipline for CASA anyway |
| Frontend charts | **Recharts / d3 treemap** | The treemap *is* the product |

## OAuth scope strategy (the most important technical decision)

| Scope | Class | Verdict |
|---|---|---|
| `drive.file` | Non-sensitive | **Insufficient** — only sees files the app created/opened; useless for whole-drive analysis |
| `drive.metadata.readonly` | **Restricted** | **✅ Chosen.** Names, sizes, parents, permissions, md5 — everything we need, and provably cannot read file contents |
| `drive.readonly` | Restricted | Overkill — grants content download; weakens trust story |
| `drive` (full) | Restricted | Only if we ever ship write features. Not V1 |

Plus non-sensitive `openid email profile` for sign-in.

Any restricted scope triggers restricted-scope verification + annual CASA
(doc 04), so we take the *narrowest* restricted scope and get the maximum
trust benefit from the unavoidable pain.

**Token handling:** access tokens kept server-side only, in memory / encrypted
at rest. V1 requests online access only (no refresh token) — we scan while the
user is present. V1.1 (scheduled scans) requests offline access *at the moment
the user enables scheduling* (incremental auth), storing the refresh token
encrypted with Cloud KMS.

## System flow

```
Browser ──> Next.js (Cloud Run)
              │  1. OAuth consent (drive.metadata.readonly)
              │  2. POST /api/scan  → entitlement check → enqueue ScanJob
              │  3. Worker pages through files.list (pageSize=1000,
              │     fields=minimal set), builds in-memory tree,
              │     computes aggregates
              │  4. Persist ONLY aggregates + report rows (24h TTL)
              │  5. UI polls /api/scan/:id → renders treemap/reports
              │
              ├──> Google Drive API
              └──> Stripe (Checkout, webhooks → entitlements table)
```

### Scan algorithm notes

- `files.list` with `fields=nextPageToken,files(id,name,mimeType,size,parents,ownedByMe,trashed,modifiedTime,shared,md5Checksum,webViewLink,permissions(type,role,emailAddress,domain,allowFileDiscovery))`.
- One pass, build `id → node` map, then link children to parents; roots =
  nodes whose parent is the root alias or missing (orphans).
- `permissions` is only populated on list for files the user owns; for others
  fall back to the `shared` boolean. Document this in the UI.
- Respect rate limits: batch pages, exponential backoff on 403/429. A 100k-file
  drive ≈ 100 list calls ≈ well under quota.
- Memory: ~200 bytes/file → 100k files ≈ 20 MB. Fine in-process; cap at 1 M
  files per scan in V1.

## Data model (everything we persist)

```
users            id, google_sub, email, created_at, last_login_at
subscriptions    user_id, stripe_customer_id, stripe_subscription_id,
                 plan, status, current_period_end          ← source of truth: Stripe webhooks
scan_jobs        id, user_id, status, started_at, finished_at,
                 file_count, total_bytes, error
scan_reports     scan_job_id, kind, payload_jsonb, expires_at (24h)
                 (folder aggregates, top-N lists, sharing-audit rows)
audit_log        user_id, event, ts   (login, scan, export, data-deletion)
refresh_tokens   user_id, token_encrypted (KMS), scopes   ← V1.1 only, opt-in
```

Deliberately **not** stored: file contents (we can't read them anyway), the
full file listing, Google access tokens beyond process memory.

A `DELETE /api/me` endpoint wipes the user's rows and revokes the Google grant
(`https://oauth2.googleapis.com/revoke`) — required for trust and GDPR, and
asked about in CASA.

## Environments

- **dev**: separate GCP project + OAuth client in "testing" mode (100 test
  users max, no verification needed), Stripe test mode.
- **prod**: its own GCP project; this is the one that goes through
  verification — keep its consent screen, scopes and domains stable.
