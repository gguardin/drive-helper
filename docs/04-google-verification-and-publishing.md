# 04 — Google Verification, CASA, and Marketplace Publishing

This is the gauntlet between "working app" and "listed app". Budget for it in
both money and calendar time. Three sequential-ish gates:

## Gate 1 — OAuth brand & restricted-scope verification

Because we request `drive.metadata.readonly` (a **restricted** scope), the
OAuth consent screen must pass restricted-scope verification before the app
can have more than 100 users / show without the "unverified app" warning.

Requirements:
- **Verified domain ownership** (Search Console) of the app's domain; the
  OAuth client, homepage, privacy policy and redirect URIs must all live on it.
- **Homepage** that clearly describes what the app does, visible link to the
  **privacy policy**, which must explicitly include the **Google API Services
  User Data Policy "Limited Use" disclosure** (verbatim-ish: data accessed via
  Google APIs is used only to provide user-facing features, never sold, never
  used for ads, never read by humans except for support/security with consent).
- **Demo video** (YouTube, unlisted is fine) showing the full OAuth flow with
  the production client ID visible, and how each requested scope is used in
  the UI. Rejections are most often for videos that don't show scope usage.
- **Scope justification** text: one paragraph per scope explaining why a
  narrower scope can't work. Ours is strong: "app computes folder sizes and
  audits sharing across the entire Drive; `drive.file` cannot enumerate
  existing files; we chose metadata-only specifically to avoid content access."
- Branding rules: app name can't imply Google endorsement ("Drive Helper" may
  be rejected for using "Drive" — have a backup name like "FolderLens" or
  "SpaceAudit"; check current branding guidance before submitting).

Timeline: brand verification days; restricted-scope review typically **2–8
weeks** with possible back-and-forth.

## Gate 2 — CASA Tier 2 security assessment

CASA (Cloud Application Security Assessment) is run by the **App Defense
Alliance** on Google's behalf. Restricted Drive scopes require an annual
**Tier 2** assessment. Step by step:

1. **It's triggered, not initiated.** After we submit restricted-scope OAuth
   verification (Gate 1), Google emails us that we're in scope for a security
   assessment and which tier applies. New apps with restricted Drive scopes
   get **Tier 2**. (Tier 3 — a full hands-on lab audit, several thousand
   dollars — is for high-risk cases like very large user counts or
   server-side storage of file *contents*, which we deliberately avoid.)
2. **Pick and pay an authorized lab.** Only Google-approved labs can issue
   the letter — TAC Security, DEKRA, Leviathan, Prescient Security,
   Bishop Fox, NetSentries are current examples. They compete on price; for a
   small single-service app, TAC Security's entry plans
   (**≈ $540–$1,800/year**) are the usual choice. Get two quotes — the
   deliverable is identical.
3. **Do the work ourselves — Tier 2 is "verified self-scan."** The lab gets
   no source-code or infrastructure access. We:
   - run the ADA-approved scanners against our own app: a **SAST scan** of
     the codebase (FluidAttacks' open-source scanner is the commonly accepted
     one) plus a dynamic/dependency scan of the deployed app;
   - fill in a **self-assessment questionnaire** mapped to OWASP ASVS
     controls: token storage, encryption in transit/at rest, access control
     on every endpoint, logging/monitoring, data deletion, vulnerability
     management process, incident-response contact;
   - upload scan output + questionnaire + evidence (screenshots, config) to
     the CASA portal / lab.
4. **Remediation round.** The lab reviews and returns findings — typically
   flagged dependency vulnerabilities, a missing security header, or an
   answer needing evidence. Fix, re-scan, re-submit. A clean codebase needs
   one round; budget for two.
5. **Letter of Validation (LoV), then Google sign-off.** The lab issues the
   LoV; Google's trust & safety team marks verification complete.
   End-to-end once testing begins: **1–3 weeks** — which is why we run it in
   parallel with Gate 1 rather than after it.
6. **The clock starts at the LoV date.** Revalidation is due **every 12
   months from that date** (not launch). Missing it can get the restricted
   scopes revoked — for this app that means the product stops working.
   Renewal is the same process but faster: questionnaire and tooling already
   exist.

How our architecture choices pay off here: metadata-only scope, no stored file
listings, tokens never client-side, KMS-encrypted refresh tokens, 24h TTL on
report data, delete-my-data endpoint, CodeQL/Dependabot in CI — each maps
one-to-one onto questionnaire items. Doc 05's checklist is essentially the
CASA prep list; building the app per doc 05 *is* most of the CASA prep.

Strategic note: CASA's annual cost is the only large unavoidable expense — and
it's also the moat. Most hobby developers see it and walk away, which is why
this niche has room for a trustworthy paid tool.

References: [CASA Tier 2 process (App Defense Alliance)](https://appdefensealliance.dev/casa/tier-2/tier2-overview),
[Complete & submit your CASA](https://appdefensealliance.dev/casa/tier-2/complete-submit),
[Google security assessment help](https://support.google.com/cloud/answer/13465431).

## Gate 3 — Workspace Marketplace listing & review

1. Enable **Google Workspace Marketplace SDK** in the prod GCP project.
2. App type: **Web app** integration (link/universal navigation), with Drive
   integration declared. (We are *not* an Editor add-on or Apps Script
   project — it's a plain web app that the Marketplace deep-links to.)
3. **App configuration:** exact OAuth scopes (must match the consent screen
   *exactly* — a mismatch is an instant rejection), OAuth client of the same
   project, support/terms/privacy URLs.
4. **Store listing assets:**
   - Name, short (max ~80 chars) + detailed description — state clearly what
     is free and what requires Pro (pricing disclosure policy)
   - App icon 128×128 (plus 32×32), 1280×800 screenshots (≥3: treemap,
     sharing audit, cleanup report), category (Productivity / "Works with
     Drive"), pricing field
   - Developer name, website, support email
5. **Review:** Marketplace team checks functionality (it must work end-to-end
   when they install it), policy compliance, scope match, listing quality.
   Typically days–2 weeks; rejections come with reasons; iterate.
6. After approval the app is publicly listed; the "Google verified" treatment
   plus CASA completion is what makes the consent screen warning-free.

## Sequencing summary

```
prod GCP project ─► consent screen (testing) ─► build & internal use
        │
        ├─► Gate 1: brand + restricted-scope verification  (2–8 wks)
        ├─► Gate 2: CASA Tier 2                            (2–4 wks, parallel)
        └─► Gate 3: Marketplace review                     (≤2 wks, after 1&2)
```

## Recurring obligations

- CASA re-assessment **every 12 months** (calendar it; lapsing can get the
  app's restricted scopes revoked).
- Re-verification if scopes, domain, branding, or privacy policy URL change —
  so **don't** casually add scopes later; it reopens the whole gauntlet
  (this is why write-features are V2-with-eyes-open).
- Keep the listing's screenshots/description in sync with the product.
- Annual review of Marketplace program policy changes.
