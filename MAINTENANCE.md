# Maintenance check

The scheduled drift check follows this list. Each item says what to compare and
what to do about a difference. Rules for what may go straight to `main` versus a
pull request are in `CLAUDE.md`: mechanical fixes directly, anything stating a
fact about Ben's life or career as a PR for him to approve.

Start from a fresh clone, run `npm ci && npm run build`, and fix the build first if
it fails.

## Recording results (every run)

No section may be skipped for being slow or tedious. Every section ends with one
recorded outcome:

    npm run drift -- record <section> <clean|changes|needs-ben|blocked> "note"

Sections: `papers`, `people`, `cv`, `travel`, `links`, `wording`. Outcomes: `clean`;
`changes` (fixes or proposals are in the PR); `needs-ben` (a question or decision for
Ben); `blocked` (could not run, with the exact error). A non-clean outcome requires a
note. "Not run" with no error is not a valid outcome.

Finish by pasting the output of `npm run drift -- status` into the PR body (CI checks
that every section has a row on `drift-check-*` PRs).

## 1. Papers (INSPIRE)

- Run `npm run refresh-papers`. If `src/data/papers-cache.json` changed, commit it
  (mechanical).
- Run `npm run check-papers`: every selected paper in `src/data/research.yaml` must be
  among Ben's INSPIRE papers (this catches a mistyped id; arXiv ids are persistent, so
  there is no need to check that they resolve). Report any id it lists (PR).
- Record `papers`.

## 2. Coauthored papers on the People page

Joint papers are matched automatically at build time (`coauthored()` in
`src/lib/inspire.ts`, surname + first initial). Run
`npm run check-people -- --cv <pdftotext output of the CV>` after the papers refresh
(§3's text extraction can supply the CV; if the CV is unavailable, run without
`--cv` and say so). It works offline from the papers cache and prints the reports
below; judge them as follows.

Reviewed decisions live in `src/data/people.yaml`, so they are not raised again: a
paper Ben has said is not a person's goes in their `exclude` list, and a confirmed
different spelling goes in `inspire_name`.

- **People with no matched papers.** Many students have no joint paper; that is
  expected and not a finding. Only the listed leads (an author on Ben's papers with
  the same surname, or the same first name and a near-identical surname) need a
  decision: if it is the same person, propose an `inspire_name` override; if not,
  ask Ben and, on his say-so, add the paper to that person's `exclude` (PR).
- **Possible false matches.** A match whose INSPIRE first name differs from the
  listed one beyond initials/accents. Ask Ben: the same person gets `inspire_name`,
  a different person gets an `exclude` entry (PR).
- **Students missing from the page.** List coauthors on papers from the last two
  years who are not on the People page and who appear in the CV's "Students and
  mentoring" section. Report them; do not add people on your own.

Record `people`.

## 3. CV

Only Ben publishes the CV (never run `make` or `make release` here), so this section
reacts only to releases he has made since the site's copy. It keeps no state: the
previous version is the PDF already in the repo.

- **Repo copy:** `public/s/lehmann_cv.pdf`
- **Ben's build:** the `lehmann_cv_public.pdf` asset of the latest release of the
  private GitHub repo `benvlehmann/CV` (the `cv-public` target: the full CV without
  "Works in preparation"). The session needs that repo attached; it does not need a
  clone. Use the release marked Latest (backfilled releases are not, and are ignored):

      gh api repos/benvlehmann/CV/releases/latest \
        --jq '.tag_name, (.assets[] | select(.name=="lehmann_cv_public.pdf") | .id, .digest)'
      mkdir -p /tmp/cv
      gh api -H "Accept: application/octet-stream" \
        repos/benvlehmann/CV/releases/assets/<id> > /tmp/cv/ben_cv.pdf

  Check that `file` reports a PDF and that `sha256sum` matches the asset's `digest`
  (given as `sha256:<hex>`).
  Read only: never create, edit or delete releases, tags or branches in that repo.
  Re-running `make release` on the same date replaces that release, so compare
  content, not tags or dates.

1. **Same file?** Compare md5 hashes of the two PDFs. If they match, skip the rest of
   this section.
2. **Same content?** Extract text from both (`pdftotext`), remove the
   `(Updated <date>)` line near the top, and compare. If the texts match, Ben rebuilt
   without changing anything: skip the rest of this section and do not copy the PDF.
3. **Content changed.** Copy Ben's build over the repo copy (PR, naming the release
   tag), and diff the two texts (with the date line removed). Only the changed lines
   are in scope:
   - Changes in "Students and mentoring": propose matching updates to
     `src/data/people.yaml` (PR).
   - Changes to name, title, institution or fellowship lines: propose matching updates
     to `src/data/site.yaml` (PR). If the role or institution changed, also note that
     `public/img/og-card.jpg` needs regenerating.
   - Never raise differences between the CV and the site in lines that did **not**
     change. Those are either already in sync or differences Ben has chosen to keep.

Record `cv` (`clean` also covers "same file" and "same content"). If the CV could not
be fetched, record `blocked` with the error.

## 4. Travel

The rule: trips that have ended (before today, Eastern time) are frozen into
`src/data/travel-archive.yaml` and committed; upcoming trips stay out of the source
and come from the calendar feed at build time. The build does the freezing; don't
edit the archive by hand for this.

- The check needs `TRAVEL_ICS_URL` set in the session environment. If it is missing,
  or the build log says `calendar feed failed` or `no calendar feed configured`,
  record `blocked` with that line; never `clean`.
- Run `TRAVEL_WRITE_ARCHIVE=1 npm run build`. It appends past feed trips that ended
  within the last 3 months to the archive (slug from the title, plus the calendar
  `uid`) and logs each as `[travel] froze into archive: ...`. Commit the change
  (mechanical). Frozen entries win over the feed from then on; slugs are never
  regenerated.
- A `[travel] past trip older than 3-month lookback` warning means a past trip was
  never frozen. Record `needs-ben` with the trip; freeze it only on his say-so, with
  `TRAVEL_LOOKBACK_MONTHS=<n>` for that one run.
- Record `travel`.

## 5. Links and wording

- Check every external link in the built site; fix or report dead ones (mechanical).
  Known false alarms: `physics.mit.edu`, `www.space.mit.edu` and `www.mttamcollege.edu`
  return 403 to non-browser clients. `darksky.slac.stanford.edu` fails TLS
  verification in the agent environment (its chain ends at emSign Root CA - G1, which
  that environment does not trust) but loads in a browser. `hujihep.com` has an
  expired certificate, but the site loads and the URL is correct (Ben, PR #37). Ben
  has checked them by hand; skip them.
- Search prose in `src/data/` and `src/content/` for time-relative wording
  ("recently", "now", "currently", "this year") and report or fix it. Cached paper
  abstracts in `papers-cache.json` are not prose and are exempt. Notes in
  `src/content/notes/` carry a `date` and are read relative to it, so they are
  exempt too (Ben, PR #34).
- Record `links` and `wording`.

## 6. Finish

- Run `npm run drift -- check`. It passes when every section is recorded `clean` or
  `changes`, and fails if any is `needs-ben` or `blocked` (or not recorded).
- When it passes, set `last_verified` in `src/data/verified.json` to today's date
  (Eastern time) in the run's pull request, alongside any fixes. The stamp claims the
  site matched its sources on that date; it goes live only when the fixes do. Still
  your call: hold it back if anything gives you a reason (for example a question for
  Ben that you recorded as `clean`), and say why in the PR.
- When it fails, do not set `last_verified`. Open a pull request only if the run
  changed files; questions for Ben and blocked checks go in the summary either way.
- Every run that changes a file opens exactly one pull request. A run with only the
  stamp to commit is titled "Drift check: all clear YYYY-MM-DD".
- Summarize what changed, what is waiting in PRs, and anything that needs Ben.
