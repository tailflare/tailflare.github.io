# docs.tailflare.com

Tailflare's library docs, on GitHub Pages.

This repo is the org's Pages site, served at `docs.tailflare.com` (see `CNAME`). Every other repo in the org that publishes to Pages shows up under it at `docs.tailflare.com/<repo>/`, so a library's docs only need its own Pages workflow, like [texzel's](https://github.com/tailflare/texzel/blob/main/.github/workflows/docs.yml).

The root itself only redirects: `index.html` and `404.html` send visitors to [tailflare.com/docs](https://tailflare.com/docs), which lists every project and library. Add a library there, in `src/data/docs.ts` of the tailflare.com site, when its docs go up.
