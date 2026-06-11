# 03 — Monetization & License Enforcement

## How money works on the Workspace Marketplace

The Marketplace has **no billing system**. Every app is "free to install"; paid
apps collect money through their own website/payment provider. Marketplace
policy requires that your listing honestly discloses the pricing model (set
the listing's pricing field to "Free trial" / "Paid with free features", and
explain tiers in the description). Users who feel bait-and-switched leave
1-star reviews, which kills a Marketplace app — so the free tier must be
genuinely useful (doc 01).

## Pricing

| Plan | Price | Contents |
|---|---|---|
| Free | $0 | 5k-file scans, treemap, teaser reports |
| **Pro** | **$5/mo or $49/yr** (annual pushed by default) | Unlimited scans, full sharing audit, cleanup reports, exports, scheduled scans |
| Team (V2) | $4/user/mo, min 5 | Shared Drives, org-wide sharing audit, admin install |

Rationale: utility apps in this space (cleaner/audit tools) sit at $3–10/mo;
$49/yr is an impulse-level business expense. Annual-first improves cash flow
and reduces churn for a tool people use in bursts. Offer a 7-day Pro trial
(no card required) instead of discounts.

Charge in USD, let Stripe Tax handle VAT/GST. Stripe fees ≈ 2.9% + 30¢ (+1.5%
international, +0.5% Tax).

## Stripe integration

1. **Products/Prices** defined in Stripe dashboard (pro-monthly, pro-yearly).
2. **Checkout:** `POST /api/billing/checkout` creates a Checkout Session bound
   to the logged-in user (`client_reference_id = user.id`,
   `customer_email` prefilled). No card forms in our app — Stripe hosts it
   (keeps us out of PCI scope; SAQ-A).
3. **Customer Portal** for upgrades/cancellations/invoices — zero support code.
4. **Webhooks** (the only writer of the `subscriptions` table):
   - `checkout.session.completed` → create/activate subscription
   - `customer.subscription.updated` / `.deleted` → update status,
     `current_period_end`
   - `invoice.payment_failed` → status `past_due` (grace period 7 days, then
     downgrade)
   - Verify webhook signatures; make handlers idempotent (store processed
     event ids).

## License enforcement — "how do we stop people using Pro without paying?"

The honest answer: **there is nothing to crack if Pro features only exist on
the server.** This is the decisive architectural choice, not an add-on:

1. **Server-side gating.** Every API route that does Pro work re-reads the
   user's entitlement from the DB *on that request*:
   `entitled = subscription.status in ('active','trialing') and now < current_period_end + grace`.
   The client gets Pro data only if the server decided to compute it. There is
   no client-side `isPro` flag that unlocks anything — the frontend flag only
   controls which buttons render.
2. **Free-tier limits enforced server-side** too: scan file-count cap and
   1-scan/week enforced in the scan worker; teaser reports are generated as
   teasers (the full rows are never sent to a free user's browser).
3. **No license keys.** Keys exist to gate offline software; we have none.
   Entitlement is a DB row controlled exclusively by Stripe webhooks.
4. **One subscription = one Google identity.** Entitlement is keyed to the
   Google account that signed in. Sharing a paid account means sharing the
   whole Google session — people don't.
5. **Abuse controls:** per-user and per-IP rate limits on scan endpoints;
   one free trial per Google account *and* per Stripe payment fingerprint;
   disposable-email signups can't get extra scans because the cap follows the
   Google account, not the email; alert on >N scans/day per account
   (scraping/resale pattern).
6. **Token/session hygiene:** short-lived signed session cookies, CSRF
   protection, sessions invalidated on subscription downgrade is *not* needed
   because checks are per-request anyway.

What we deliberately don't do: client-side obfuscation, "offline grace
licenses", hardware locks. They add support burden and crack incentive while
the server-side model is simply uncrackable short of compromising the server.

## Revenue operations checklist

- [ ] Stripe account, business profile, payout bank account
- [ ] Decide legal entity (sole proprietor is fine to start; LLC ≈ trust +
      liability separation — recommended before charging, not a blocker for dev)
- [ ] Stripe Tax enabled; terms of service + refund policy pages (simple:
      14-day no-questions refund — cheaper than disputes)
- [ ] Dunning emails via Stripe smart retries
- [ ] Receipts/invoices from Stripe (no custom code)
- [ ] Track: visitors → installs → first scan → trial → paid (Plausible or
      PostHog; cookieless keeps the privacy page clean)
