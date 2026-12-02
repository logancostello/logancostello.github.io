# Demo Tape theme snapshot

Saved copy of the site's branding when it was called "Demo Tape"
(cassette favicon + cassette wordmark in the nav).

To restore it, from the site root:

    cp -R .themes/demo-tape/. . && rm README.md

Then restart `jekyll serve` (the title lives in _config.yml).
Jekyll ignores dot-folders, so this folder is never published.
