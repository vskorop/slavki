# Slavki website

Static site on GitHub Pages (Jekyll, no plugins, no build step of our own).

| URL | Source |
| --- | --- |
| `/` | `index.html` → `_layouts/home.html`, strings in `_data/i18n/en.yml` |
| `/privacy/` | `privacy.md` (the only source of the policy text) → `_layouts/privacy.html` |
| `/s/#XXXX-XXXX` | `s/index.html`: share-code page, inline script, `noindex` |

**Do not change the `/privacy/` and `/s/` URLs**: the app opens them and share
links have already been sent.

- Placeholders (store links, App Store id, support email, screenshots,
  languages) live in `_data/site.yml`.
- Screenshots: put `hero.png`, `step-1.png`, `step-2.png`, `step-3.png` in
  `assets/screenshots/`; they replace the grey slots automatically.
- New language: copy `_data/i18n/en.yml` to `<code>.yml`, translate, add
  `<code>/index.html` with `layout: home` and `lang: <code>`, set `ready: true`
  in `_data/site.yml`.
- No cookies, analytics, web fonts or third-party requests. JS only on `/s/`.

Local preview: `jekyll serve` (Jekyll 3.10+ or 4.x with `kramdown-parser-gfm`).
