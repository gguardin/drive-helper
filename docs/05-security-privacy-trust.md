# 05 — Security, Privacy & Earning Trust

Users are granting a stranger's app visibility into every filename in their
Drive. Trust is not a marketing layer here; it's the product's main adoption
barrier and therefore the moat once earned.

## The trust story (what we tell users, and must keep true)

1. **"We can't read your files."** Metadata-only scope; the consent screen
   itself proves it (it asks for "view metadata", not "view files").
2. **"We don't keep your data."** Scan results live 24 h then auto-delete;
   we never store the file listing itself; one click deletes everything and
   revokes our access.
3. **"We're verified."** Google restricted-scope verification + CASA Tier 2
   Letter of Assessment, stated on the site.
4. **"You can check."** Public privacy policy with the Limited Use disclosure,
   a plain-English "What we access and why" page (scope-by-scope table), a
   security page (security.txt, disclosure contact), real company name and
   contact.
5. **Read-only in V1.** The app cannot change, share, or delete anything —
   worst case is exposure of metadata, and we minimize even that.

## Security requirements (also the CASA prep checklist)

### Application
- [ ] All endpoints require an authenticated session; Pro endpoints
      re-check entitlement per request (doc 03)
- [ ] OAuth `state` parameter + PKCE on the auth flow; exact redirect URIs
- [ ] httpOnly, Secure, SameSite=Lax session cookies; CSRF tokens on
      state-changing routes; sane session expiry (7 d)
- [ ] Input validation on every route (zod schemas); no Drive query strings
      built from raw user input
- [ ] Security headers: CSP, HSTS, X-Content-Type-Options, frame-ancestors
- [ ] Rate limiting per user + per IP (scan endpoints especially)
- [ ] Stripe webhook signature verification; idempotent handlers
- [ ] No secrets in the repo — GCP Secret Manager; rotate on any suspicion

### Data
- [ ] TLS everywhere (Cloud Run default); DB encryption at rest (default)
- [ ] Google tokens: access tokens in process memory only; refresh tokens
      (V1.1) encrypted with Cloud KMS, scoped column access
- [ ] `scan_reports` TTL 24 h, enforced by a scheduled purge job
- [ ] `DELETE /api/me`: wipe user rows, revoke Google grant, cancel Stripe
      subscription pointer, confirmation email
- [ ] Logs: never log tokens, file names, or permission emails; log only ids
      and counts
- [ ] Backups: DB backups contain no Drive metadata (only the TTL'd
      aggregates — acceptable; they expire from backups per retention ≤ 30 d)

### Operations
- [ ] Dependency scanning (Dependabot + `npm audit` in CI); SAST in CI
      (CodeQL) — CASA will ask for exactly this
- [ ] Error monitoring (Sentry) with PII scrubbing on
- [ ] Uptime check + alerting; documented incident-response contact
      (security@<domain>, listed in security.txt and the privacy policy)
- [ ] Access to prod limited to owner; 2FA (security keys) on the Google
      account that owns the GCP project and on Stripe — **this account is the
      crown jewels; losing it = losing the business**
- [ ] Written 1-page incident response plan + data-breach notification
      commitment (72 h, GDPR-style)

## Privacy/legal documents to write (templates exist; have them reviewed)

- **Privacy policy** — must name: data accessed (Drive metadata), purpose,
  retention (24 h reports, account data until deletion), processors (Google
  Cloud, Stripe, email provider, Sentry), Limited Use disclosure, GDPR/CCPA
  rights, contact. Use a generator as a base, then make it match reality —
  Google reviewers actually read it.
- **Terms of service** — liability cap, acceptable use, refunds (14 d).
- **Subprocessor list** + **Data deletion instructions** page (Marketplace
  listing links to it).
- If EU users: you are the controller; Google/Stripe DPAs are click-through.

## What honest marketing looks like for this category

- Lead with the consent screen screenshot annotated: "this is everything we
  can see."
- Publish the CASA letter date and verification status on a /security page.
- A short "How it works" with the 24-hour deletion claim.
- Respond to every Marketplace review, especially negative ones, publicly and
  fast — reviews are the #1 install driver on the Marketplace.
