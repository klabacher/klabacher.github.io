# klabacher.github.io — João Klabacher

Personal landing page for João Klabacher: front-end developer (TypeScript/React)
and Psychology student selling hand-coded landing pages for therapists and
clinics on Fiverr (Basic US$ 50 · Practice US$ 90 · Complete US$ 150,
delivered as ready-to-host files).

Live (once deployed): https://klabacher.github.io/

## Highlights

- **Trilingual EN / ES / PT-BR** with an instant language switcher in the
  header. Choice persists in `localStorage` (`klabacher-lang`); first visit
  follows `navigator.language`; `?lang=en|es|pt` forces a language (handy
  for sharing a link already in the reader's language). `<html lang>`, page
  title and meta description switch too.
- **Creative, editorial design** — cream / deep green / amber palette,
  Fraunces + Inter, hand-drawn inline SVG illustration, rotating seal,
  keyword marquee, organic wave dividers, grain texture, dotted patterns,
  asymmetric demo/package cards. No page-builder look, no purple gradients.
- **Conversion-first structure** — dual hero CTA, credibility strip
  (microsoft/WSL, 31k+ extension downloads, Psychology 7th semester),
  large live-demo cards, highlighted middle package, honest
  included/not-included block, 4-step process, FAQ, strong final CTA.
- **SEO** — per-language title/description, canonical, hreflang alternates,
  Open Graph/Twitter cards, JSON-LD (`Person` + `ProfessionalService` with
  the three offers), `sitemap.xml`, `robots.txt`, inline SVG favicon.
- **Accessible & light** — semantic landmarks, single `h1`, visible focus,
  AA contrast, `prefers-reduced-motion` disables animation/marquee,
  mobile-first responsive with a functional mobile menu.

## Stack

Plain HTML/CSS/JS in a single `index.html`. No build step, no framework.
Only external dependency: Google Fonts (Fraunces + Inter).

## Structure

```
site-klabacher/
├── index.html          # the whole site (CSS + JS + i18n inline)
├── assets/
│   ├── demo-psicologa.png   # thumbnail — psychotherapy demo
│   ├── demo-clinica.png     # thumbnail — nutrition clinic demo
│   └── og-cover.png         # social preview image
├── sitemap.xml
├── robots.txt
└── README.md
```

The two concept demos live in their own repositories and are linked, not
copied:

- https://klabacher.github.io/demofiverr-psicologa/
- https://klabacher.github.io/demofiverr-clinica/

## Run locally

```bash
cd site-klabacher
python3 -m http.server 8000
# open http://localhost:8000  (try ?lang=pt or ?lang=es)
```

## How i18n works

All copy lives in one `I18N` dictionary at the bottom of `index.html`, with
identical keys for `en`, `es` and `pt`. Elements opt in via attributes:

- `data-i18n="key"` — sets `innerHTML` (allows `<em>`, `<strong>`, …)
- `data-i18n-alt="key"` — sets `alt`
- `data-i18n-aria="key"` — sets `aria-label`

`meta_title`, `meta_desc` and `marquee` (pipe-separated words) are applied
specially. To add a string: add the key to **all three** languages, then
reference it in the markup. Proper nouns (TypeScript, React, GitHub, plan
names Starter/Practice/Complete) intentionally stay untranslated.

## Deploy (GitHub Pages)

This folder is meant to be the root of the `klabacher.github.io` repository:

```bash
git init && git add . && git commit -m "site: trilingual landing page"
git branch -M main
git remote add origin https://github.com/klabacher/klabacher.github.io.git
git push -u origin main
# then: repo Settings → Pages → Deploy from branch → main / (root)
```

## TODO

- [ ] Replace the Fiverr "coming soon" `href="#"` with the real gig URL
      (marked `<!-- TODO João: ... -->` in `index.html`).
- [ ] Replace the email "coming soon" `href="#"` with a public `mailto:`.
- [ ] After the first reviews, revisit package prices (see the Fiverr
      strategy notes) and update the JSON-LD offers to match.
