# 01 — Goals & Product Spec

## Goals

1. **Ship a small, genuinely useful Drive utility** that solves problems Drive's
   own UI doesn't: folder sizes, sharing visibility, cleanup candidates.
2. **Earn recurring revenue** from individual users and small teams via a
   self-serve Stripe subscription. Target: first paying customer within 1 month
   of Marketplace listing; $500 MRR within 6 months as a realistic early goal.
3. **Stay simple.** One web app, one Google API (Drive), one payment provider.
   No mobile apps, no admin SDK, no AI features in V1.
4. **Be the most trustworthy app in the category**: metadata-only scope, no
   long-term storage of file metadata, public privacy policy, verified + CASA
   certified.

## Target users

- **Primary:** individuals and freelancers whose Drive/Google One storage is
  full and who can't tell what is taking the space ("why is my 100 GB full?").
- **Secondary:** small business owners / team leads worried about what their
  staff has shared publicly or with personal accounts.
- **Not targeted in V1:** large enterprises (they have DLP tools and require
  admin-install, SSO, DPAs — revisit in V2).

## Core features

### F1 — Folder size explorer (the hook, free + paid)
- Full scan of My Drive via `files.list` (metadata only: id, name, mimeType,
  parents, size, owners, modifiedTime, shared, permissions summary).
- Compute recursive folder sizes; render as an expandable tree and a treemap.
- Show per-folder: total size, file count, largest items, last-modified.
- Handle Drive quirks: files with multiple parents (count once toward quota,
  show in all locations), orphaned files (no reachable parent — surface them,
  users love finding these), Google-native files (Docs/Sheets report size 0 —
  label them, don't pretend they use quota), shortcuts (don't follow), Trash
  (separate bucket, "empty trash" reminder).

### F2 — Sharing audit (the differentiator, mostly paid)
- For every file/folder, classify exposure: private / shared with specific
  people / shared with domain / **anyone-with-link** / **public on the web**.
- Reports: "Everything visible outside your account", "Everything anyone-with-
  link", "Files shared with a specific person/email", "Folders whose contents
  have mixed permissions".
- Each row deep-links to the file's Drive sharing dialog so the user fixes it
  in Drive's own UI. **V1 makes no write calls** — this keeps us read-only,
  which simplifies CASA, the consent screen, and the trust story.

### F3 — Cleanup reports (paid)
- Duplicate finder: group by (md5Checksum) where available, else (name, size).
  Metadata-only — no content reading needed; Drive supplies md5 for binary files.
- Largest 100 files; files not modified in 1/2/5 years; large files in Trash;
  videos/photos buckets; files owned by others vs. owned by you (only owned
  files count against your quota — a chronic source of confusion).
- Export any report to CSV / Google Sheet.

### F4 — Scheduled re-scans & alerts (paid, V1.1)
- Weekly background re-scan (requires refresh token / offline access).
- Email digest: storage delta, newly externally-shared files. This is the
  retention feature that justifies a subscription rather than a one-time fee.

### Feature gating (free vs. Pro)

| Capability | Free | Pro |
|---|---|---|
| Folder size scan | up to 5,000 files, 1 scan/week | unlimited |
| Treemap & tree view | ✓ | ✓ |
| Sharing audit | top 10 exposed items (teaser) | full reports |
| Duplicates / cleanup reports | counts only (teaser) | full lists |
| CSV / Sheets export | — | ✓ |
| Scheduled scans + email alerts | — | ✓ (V1.1) |

The free tier must deliver a real "aha" (the treemap) while the teasers create
the upgrade pressure ("we found 214 externally shared files — upgrade to see
them").

## Non-goals (V1)

- No file modification of any kind (no permission changes, no deletes, no
  moves). Read-only.
- No Shared Drives support in V1 (needs `supportsAllDrives` handling and team
  billing; V1.1 candidate and a good Pro/Team upsell).
- No Gmail/Photos/other Google services.
- No admin-install / domain-wide delegation in V1.
- No native mobile apps. The web app should merely be responsive.

## Suggested additional features (backlog, validate before building)

- **Permission bulk-fix** (write scope — only add if users demand it; it
  upgrades the OAuth scope to full `drive` and complicates CASA).
- **Shared Drives + team seats** (Team plan, per-seat pricing).
- **Storage trend chart** over time (needs storing aggregate numbers only).
- **"Files shared with ex-collaborator X" offboarding report.**

## Success metrics

- Install → completed first scan conversion ≥ 60%.
- Free → paid conversion ≥ 3% of users who complete a scan.
- Scan failure rate < 2%; p95 scan time < 60 s for 50k files.
- Marketplace rating ≥ 4.5 (trust is the moat; reviews mentioning "safe",
  "read-only" are the goal).
