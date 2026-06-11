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

Restricted Drive scopes require an annual **CASA (Cloud Application Security
Assessment) Tier 2**, performed by a Google-authorized lab (e.g. TAC Security
"Empanelled CASA Lab"; pricing roughly **$540–$1,800/year** depending on plan;
must be **revalidated every 12 months** from the Letter of Assessment date).

What it involves (Tier 2 = mostly automated + questionnaire, not a full
hands-on pentest):
- Self-assessment questionnaire based on OWASP ASVS controls.
- Automated scanning (SAST/dependency scan — they typically run or accept
  FluidAttacks/similar output against your repo) and a deployed-app scan.
- Evidence of: encryption in transit (TLS) and at rest, access control on
  every endpoint, secure token storage, logging/monitoring, vulnerability
  management process, data deletion capability, incident response contact.

How our architecture choices pay off here: metadata-only scope, no stored file
listings, tokens never client-side, KMS-encrypted refresh tokens, 24h TTL on
report data, delete-my-data endpoint — each maps directly onto ASVS questions.
Doc 05's checklist is essentially the CASA prep list.

Plan: start CASA as soon as the prod app is feature-frozen; it can run in
parallel with Gate 1's review. Budget 2–4 weeks for the process and one
remediation round.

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
