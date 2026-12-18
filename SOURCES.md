# Sources

The source repository these docs are written from, and the releases they have been checked
against. The Classic docs refresh in smatechnologies/landing-page (`automation/run-refresh.sh`)
reads this file, and the refresh (`automation/refresh-prompt.md` there) writes it. Nothing here is
published: the site mirrors `docs/`, `static/` and `sidebars.js` only.

## Source repository

- **Product:** Commvault Connector
- **Repo:** https://github.com/Continuous-GHE/CommVault (private)
- **Integration branch:** `develop`. Code there is not documented until a release contains it.
- **A release is** a tag matching `^[0-9]+\.[0-9]+\.[0-9]+(\.[0-9]+)?$`.
- **Clone:** the automation's own, at `~/src/classic-sources/CommVault` unless `REFRESH_SOURCE`
  says otherwise. Cloned without a checkout and never written to. Never a developer's working clone.

## Release ledger

Every release listed here has been handled: documented by the refresh, or already covered by the
docs when the automation was installed. A release in the source that is **not** listed is a new
release, and the next run documents it. The refresh adds each version it documents, newest first.
**Never remove one**: the run would document that release again.

<!-- release-ledger:start -->
26.0.1
<!-- release-ledger:end -->

## Baseline (2026-12-18)

The automation was installed on 2026-12-18. The newest release in the release notes is **2.0.1**. Releases up to it are in the ledger.

**Released but not yet in the release notes.** These are left out of the ledger, so the first run
documents them, oldest first. The refresh removes each line once it is documented.

*None. 26.0.1 was documented on 2026-12-18.*

The pages were **not** re-verified against the latest release at install. A full check does
that, and runs only when someone asks for it (`run-refresh.sh --repo <name> --full`).

**Setup note:** The release notes number releases 2.0.x; the tag is 26.0.1. Check the first catch-up section's version name.

## Upcoming on `develop`

Rewritten by each weekly full check: doc-impacting changes on `develop` that no release
contains yet. Early warning for writers, not documentation.

Checked 2026-12-18 (`26.0.1..origin/develop`): no doc-impacting changes.

- CON-3113: adds a vulnerability check to the build pipeline. No doc impact.

## Delta history

Newest first. One entry per release documented: the release, its previous release, the pages
changed and the tickets behind them, and the tickets judged to have no doc impact.

- 2026-12-18: **26.0.1**, previous release: none in the source (26.0.1 is the first tag; the
  repository was imported in "Initial data structure", so the whole product was read at 26.0.1).
  The docs' previous release, 2.0.1, has no tag in this source.
  - `docs/release-notes.md`: added the 26.0.1 section (version numbering, package name).
  - `docs/installation.md`: package name `CommVaultConnector-win.zip` starting with 26.0.1;
    `DEBUG` and `USE_TLS` corrected from required to optional with their defaults (the code reads
    both only when present).
  - `docs/operation.md`: removed completion code 99 (no path in the code produces it); a missing
    `USER_PASSWORD` ends with code 3; log example version updated to 26.0.1.
  - No ticket keys on the doc-impacting commits. No doc impact: CON-1810 (CODEOWNERS), the
    pre-release artifact folder fix, README and `.gitignore`.

## Coverage

What the released product has that no page documents yet. Rewritten by each coverage check (weekly full check, or `--backfill`).

_No coverage check has run yet._

## Full-check history

Newest first. One line per weekly full check, even when nothing was wrong.

*None yet.*
