# thatcouldbefun.co

The That Could Be Fun site, rebuilt by hand from the Canva version (Dec 2026). Plain HTML and CSS, with no build step
and no framework, so it can be opened, edited and hosted anywhere.

- `index.html`: all the words. Each section (`#home`, `#about`, `#nick`, `#how-it-works`, `#contact`) is a `<section>`.
- `why-fun.html`, `what-about-ai.html`: two inner pages. They repeat the header and contact block from `index.html`, so a menu change needs making in all three files.
- `assets/styles.css`: the look. Colours and fonts are at the top in `:root`.
- `assets/img/`: images (WebP). `assets/fonts/`: self-hosted fonts, so visitors' browsers never call Google.
- `favicon.svg`: the browser-tab icon (replaces Canva's "C").

## Fonts
- Headings: **Permanent Marker** (same as the Canva site; Apache 2.0).
- Body: **Outfit** (SIL OFL). The Canva site used *Nourd*, a paid font licensed only inside Canva, so it
  can't come with us. Outfit is the closest free match.

## Preview locally
    python3 -m http.server 8000    # then open http://localhost:8000

## Domain notes
- Registrar and DNS: IONOS. Email: Google Workspace (MX records), **leave the MX and SPF records alone** when moving the site.
- Canva currently serves the site through an A record plus two `canva-domain-verify` TXT records. Remove those only
  after the new host is live.
