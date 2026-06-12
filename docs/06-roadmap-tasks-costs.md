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

## Costs — year-1 outlay, line by line

Two scenarios: *bare minimum* (free tiers, DIY everything, no legal entity
yet) vs. *recommended* (LLC before charging, a legal pass on the policies,
paid tooling tiers).

| Line item | Bare minimum | Recommended | Notes |
|---|---|---|---|
| Domain | $12 | $12 | One domain; app, privacy policy and OAuth all live on it |
| GCP hosting (Cloud Run + small Cloud SQL) | ~$240 ($20/mo) | ~$600 ($50/mo) | Cloud Run scales to zero; the DB is the floor. Firestore instead of Cloud SQL pushes the minimum near $0 |
| **CASA Tier 2 lab** | $540 | $1,000–1,800 | The big mandatory line; cheapest lab plan vs. one with more hand-holding. See doc 04 |
| Transactional email | $0 | $180 ($15/mo) | Resend/Postmark free tiers cover low volume at first |
| Monitoring (Sentry, analytics) | $0 | ~$300 | Free tiers are genuinely enough until traction |
| LLC formation + annual fee | $0 | $150–1,300 | Optional for development; recommended before charging (liability separation, looks better on the listing). Varies hugely by state |
| Legal pass on privacy/ToS | $0 (templates) | $300–1,000 | Google reviewers read the privacy policy; a carefully edited template is acceptable, a lawyer pass is safer |
| Misc (icon/screenshots, demo video) | $0 (DIY) | ~$100–200 | |
| **Total fixed, year 1** | **≈ $800–1,000** | **≈ $2,600–4,500** | |

Deliberately **not** in the fixed table:

- **Stripe fees are proportional, not fixed**: 2.9% + 30¢ per transaction
  (+0.5% with Stripe Tax, +1.5% on international cards). A $49 annual
  subscription nets ≈ $46.80 domestic. They only exist when revenue exists.
- **Your time** — roughly 6 weeks of build plus review-waiting time — is the
  real biggest cost.

**Break-even:** at ≈ $47 net per annual subscriber, bare minimum breaks even
at ~20 subscribers; the recommended scenario at ~55–95.

**Cost shape after year 1:** the one-time items (legal, formation, design
assets) don't recur, so year 2 drops to roughly CASA renewal + hosting + LLC
annual fee ≈ **$1,200–2,500/yr**.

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
