# 06 — Roadmap, Task Breakdown, Costs & Risks

Assumes one developer, part-time-to-full-time. Calendar time is dominated by
Google's reviews, not by coding — so the plan front-loads everything reviewers
need and runs reviews in parallel with polish.

## Phase 0 — Foundations (week 1)

- [ ] Pick final app name (check Marketplace + Google branding rules + domain
      availability) and buy the domain
- [ ] Create **two GCP projects** (dev, prod); enable Drive API + Marketplace
      SDK; configure dev OAuth consent screen in *testing* mode with
      `drive.metadata.readonly openid email profile`
- [ ] Verify domain in Search Console; set up Cloud Run + Cloud SQL skeleton,
      CI (GitHub Actions: lint, test, CodeQL, deploy)
- [ ] Stripe account (test mode), legal-entity decision started
- [ ] Repo scaffolding: Next.js + TS, auth flow working end-to-end against dev

## Phase 1 — MVP scanner (weeks 2–4)

- [ ] Scan worker: paged `files.list`, tree builder, aggregates
      (sizes, counts, orphans, trash, multi-parent handling)
- [ ] Folder-size UI: tree view + treemap, scan progress state
- [ ] Sharing classifier + the 4 audit reports (behind a feature flag)
- [ ] Cleanup reports: duplicates (md5), largest, oldest, owned-by-others
- [ ] `scan_reports` TTL purge job; `DELETE /api/me` (wipe + revoke)
- [ ] Error handling: token expiry mid-scan, rate-limit backoff, >1M file cap
- **Exit criteria:** you and 5 test users scan real drives successfully;
  p95 < 60 s @ 50k files

## Phase 2 — Billing & gating (weeks 5–6)

- [ ] Stripe Checkout, Customer Portal, webhook handlers + idempotency
- [ ] Entitlements table; server-side gating of Pro routes; free-tier caps
      (5k files, 1 scan/week) in the worker; teaser report generation
- [ ] Trial logic (7-day, one per Google account); dunning/grace (7 d)
- [ ] Pricing page, ToS, refund policy
- **Exit criteria:** full money loop in test mode — subscribe, feature unlock,
  cancel, downgrade, re-subscribe

## Phase 3 — Trust & verification package (weeks 6–8, overlaps 2)

- [ ] Marketing site: homepage, /privacy (with Limited Use disclosure),
      /security, /how-it-works, data-deletion instructions
- [ ] Security checklist from doc 05 completed; Sentry, rate limits, headers
- [ ] Prod deploy; consent screen finalized; demo video recorded
- [ ] **Submit OAuth restricted-scope verification** (Gate 1)
- [ ] **Engage CASA lab, start Tier 2** (Gate 2) — run in parallel
- [ ] While waiting: beta with up to 100 users (testing-mode limit),
      fix what they hit, collect testimonials

## Phase 4 — Marketplace launch (weeks 9–12, dependent on review latency)

- [ ] Listing assets: icon, 3+ screenshots, descriptions w/ pricing disclosure
- [ ] **Submit Marketplace review** (Gate 3) once Gates 1–2 pass
- [ ] Switch Stripe live; payout account verified
- [ ] Launch: Product Hunt, r/gsuite & r/googledrive (where the "drive full"
      questions live), SEO pages ("google drive folder size", "find what's
      taking space in google drive" — high-intent, low-competition queries)
- [ ] Support inbox + canned answers; review-response routine

## Phase 5 — Post-launch (ongoing)

- [ ] V1.1: scheduled scans + email digests (offline access, KMS), storage
      trend chart
- [ ] Funnel metrics → iterate on teaser/upgrade points
- [ ] Calendar: CASA annual renewal, policy-change review
- [ ] Evaluate V2: Shared Drives + Team plan; permission bulk-fix (scope
      upgrade — decide consciously, see doc 04)

## Costs

| Item | One-time | Recurring |
|---|---|---|
| Domain | ~$12/yr | $12/yr |
| GCP (Cloud Run + small Cloud SQL + KMS) | — | ~$30–80/mo early |
| **CASA Tier 2 lab** | — | **~$540–1,800/yr** |
| Stripe | — | 2.9% + 30¢/txn (+Tax 0.5%) |
| Email (Postmark) | — | ~$15/mo |
| Sentry / Plausible | — | $0–26/mo (free tiers OK) |
| LLC formation (recommended) | ~$100–500 | ~$50–800/yr by state |
| Legal review of privacy/ToS (optional but wise) | ~$300–1,000 | — |

**Realistic year-1 outlay ≈ $2,000–4,500.** Break-even ≈ 50–90 Pro annual
subscribers.

## Top risks & mitigations

| Risk | Mitigation |
|---|---|
| Restricted-scope verification rejection loops | Follow doc 04 to the letter; video that explicitly shows each scope in use; narrow scope helps |
| Name rejected for "Drive" branding | Backup names chosen in Phase 0 before assets are made |
| CASA cost/renewal burden for a small app | Cheapest authorized lab tier; architecture already minimizes findings |
| Google ships folder sizes natively | Sharing audit + cleanup are the durable value; sizes are the hook, not the moat |
| Low free→paid conversion | Teaser mechanics (counts visible, rows locked); annual-first pricing; iterate with funnel data |
| Refunds/disputes | 14-day no-questions refund; Stripe Radar |
| Account takeover of the GCP/Stripe owner | Hardware-key 2FA, no shared credentials |
| Scans hammering quota / cost blowups | Per-user rate limits, 1M-file cap, Cloud Run max-instances set |
