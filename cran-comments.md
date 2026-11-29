# cran-comments — cardargus 0.3.1

## Resubmission

This is a resubmission. The previous upload (2026-11-29) was stopped by the
incoming pre-tests with one NOTE:

    checking HTML version of manual ... NOTE
    migrate_font_cache.Rd:23: Error: <hash> is not recognized!

A file-name placeholder written as `<hash>` in the documentation was being
passed through as raw HTML. It is now marked up as verbatim text, and the
rendered HTML of all Rd files was scanned for other unrecognized tags (none).

## Submission summary

This is a patch release with bug fixes only; there are no API changes.

* **Full-font embedding picked the wrong Google Fonts block.** The Google
  Fonts CSS API returns one `@font-face` block per script, Cyrillic first; the
  download fallback took the first `url()`, so the cached "full" font could
  not render Latin text. The downloader now selects the block whose
  `unicode-range` covers Basic Latin.
* **Text beyond the *latin* block.** When the card text uses code points
  outside Basic Latin + Latin-1 Supplement, the extra blocks that cover them
  (*latin-ext*, *vietnamese*, ...) are downloaded and embedded with their
  `unicode-range`. Latin-only cards produce byte-identical output.
* **Downloads are validated** by their magic bytes (WOFF2, TTF/OTF); invalid
  or failed downloads are removed from the cache instead of being reused.
* **One-time cache migration.** Full fonts cached by earlier versions are
  moved to a quarantine folder inside the package's own cache directory and
  re-downloaded on demand. Nothing is deleted, and nothing outside the cache
  directory is touched.

## R CMD check results

0 errors | 0 warnings | 0 notes on the CRAN pre-test flavors, apart from the
NOTE fixed above. Locally the HTML validation is skipped (the HTML Tidy
shipped with macOS is too old), which is how that NOTE was missed.

Verified locally with `R CMD check --as-cran --run-donttest`. The font cache
policy from previous releases is retained: checks never write to the user's
home filespace (cache is routed to a session temp dir under `R CMD check`),
and no test downloads fonts during checks.

## Test environments

* local: macOS, R 4.6.0

## Reverse dependencies

There are no reverse dependencies.
