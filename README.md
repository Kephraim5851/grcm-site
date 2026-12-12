# GRCM website

The public site for GRCM and its app, Slant. Plain HTML and one stylesheet, served as a static site.
There is no build step and no server.

| Page | File |
|---|---|
| GRCM home | `index.html` |
| Slant | `slant/index.html` |
| Slant support | `slant/support/index.html` |
| Slant privacy policy | `slant/privacy/index.html` |
| Slant terms of use | `slant/terms/index.html` |
| Not found | `404.html` |

`assets/` holds the stylesheet and the Slant logo files. `.nojekyll` tells the host to serve the
files as they are.

## Publishing (GitHub Pages)

The site is a GitHub Pages project site: a public repository named `grcm-site` on the owner's
GitHub account, served from its `main` branch at the account's `github.io` address plus
`/grcm-site/`. Every link in the pages is relative, so the same files also work at the root of a
custom domain.

1. On GitHub: New repository, name `grcm-site`, Public, no README (this folder has one).
2. Here: `git remote add origin <the repository's address>` and `git push -u origin main`.
   The pre-push hook runs the checker first.
3. On GitHub: the repository's Settings, Pages, Source "Deploy from a branch", branch `main`,
   folder `/ (root)`, Save. The site is up within about ten minutes.
4. Google's Search Console (for the Play Console organization account): add a URL-prefix property
   for the site's full address, pick "HTML file", download the file Google gives, put it at the
   root of this folder, commit and push, then press Verify. Keep the file in the tree afterwards.

## The legal pages

- The privacy policy and the terms of use are published (2026-12-12). Each has a copy inside the
  app with the same words: a change to one is a change to the other, and the date at the top moves.

## Checks

Run `sh tools/install-hooks.sh` once per clone to turn on the commit checks. They are the same
checks the app's repository uses: `python3 tools/attribution_grep.py --all` reads the whole tree.
