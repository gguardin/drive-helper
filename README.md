# Drive Helper

A simple, trustworthy Google Workspace Marketplace app that answers the questions
Google Drive can't: **how big are my folders, who can see my files, and what can I
safely clean up** — with a paid Pro tier for power features.

This repository currently contains the complete development plan. Code comes next.

## The product in one paragraph

Drive Helper connects to a user's Google Drive (metadata only — it never reads file
contents), scans it, and presents: folder sizes as a navigable treemap, a sharing
audit (everything shared externally, publicly, or with "anyone with the link"),
duplicate detection, and largest/oldest-file cleanup reports. Free users get a
limited scan; Pro subscribers ($49/yr or $5/mo via Stripe) get unlimited scans,
full reports, exports, and scheduled re-scans with email alerts.

## Plan documents

| Doc | Contents |
|-----|----------|
| [docs/01-goals-and-product-spec.md](docs/01-goals-and-product-spec.md) | Goals, target users, feature spec (free vs. paid), non-goals |
| [docs/02-architecture.md](docs/02-architecture.md) | Tech stack, system design, data model, OAuth scope strategy |
| [docs/03-monetization-and-licensing.md](docs/03-monetization-and-licensing.md) | Pricing, Stripe integration, server-side license enforcement (anti-piracy) |
| [docs/04-google-verification-and-publishing.md](docs/04-google-verification-and-publishing.md) | OAuth verification, CASA Tier 2 assessment, Marketplace listing & review |
| [docs/05-security-privacy-trust.md](docs/05-security-privacy-trust.md) | Security requirements, data handling policy, how we earn user trust |
| [docs/06-roadmap-tasks-costs.md](docs/06-roadmap-tasks-costs.md) | Phased task breakdown, timeline, running costs, risks |
| [docs/07-dev-environment.md](docs/07-dev-environment.md) | Requirements to run the project locally, env vars, accounts needed |

## The three facts that shape everything

1. **Whole-drive analysis requires a "restricted" OAuth scope**
   (`drive.metadata.readonly`). That triggers Google's restricted-scope
   verification **plus an annual CASA Tier 2 security assessment**
   (≈ $540–$1,800/year through an authorized lab). This is the single biggest
   cost and schedule item — see doc 04.

2. **The Marketplace does not handle payments.** Apps are listed as free to
   install; you charge users yourself (Stripe Checkout + subscriptions) and the
   listing must disclose the pricing. See doc 03.

3. **Metadata-only access is our trust story.** The app never requests
   permission to read or modify file contents. "We can see names, sizes and
   sharing settings — never what's inside your files" is both the honest truth
   and the marketing message. See doc 05.

## Status

- [x] Development plan written
- [ ] GCP project + OAuth consent screen (dev)
- [ ] MVP scanner + folder-size report
- [ ] Stripe billing + entitlements
- [ ] OAuth restricted-scope verification + CASA
- [ ] Marketplace listing published
