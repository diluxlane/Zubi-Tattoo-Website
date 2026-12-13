# ZUBI Tattoo — Tattoo studio website

A recreation of the ZUBI Tattoo studio website: a single-page studio site with a floating nav, a work gallery with lightbox, price list, artists, FAQ, a password-protected studio panel, and Vercel functions for page state, uploads and anonymous statistics.

**Live:** https://zubi-tattoo-website-zyberlane.vercel.app

![Hero](screenshot-hero.png)

## Source and credit

- Original repository: [zubitattoostudio-sudo/ZubiTattoos](https://github.com/zubitattoostudio-sudo/ZubiTattoos), pinned at commit `a192ea484857a5aecb263a5b6fd25566b15e310e` (`main`, 2026-11-09).
- Inspired by AlexKnew.
- Recreated by Zyberlane. This is an independent concept project, not affiliated with, endorsed by or commissioned by ZUBI Tattoo or the original creator. The studio name, copy, photography, prices and contact details are kept from the original as part of the recreation.

## What changed from the original

- **English only.** The Polish, Ukrainian and Russian interface versions are gone: the four-language dictionary keeps English, the panel's language tabs collapse to EN, and the panel's per-language text fields read and write plain strings instead of language maps.
- **Language switcher removed** from the header, the header menu and the mobile menu sheet, with its JavaScript (popover placement, `localStorage`, `?lang=` handling) and its markup. The page renders in English and sets `lang="en"`.
- **Head metadata in English:** title, description, Open Graph, `og:locale` `en_GB` and `knowsLanguage: ["en"]`. The `hreflang` alternates are dropped. `seoTitle`/`seoDesc` still come from the original's English panel dictionary, so the runtime metadata is the original English copy.
- `robots.txt` and `sitemap.xml` point at this deployment instead of `zubitattoo.com`.
- **Footer credits** follow the Zyberlane pattern: "Presented by Zyberlane" linking to zyberlane.com, plus a small "i" that opens a credits card with the concept note, "Inspired by AlexKnew", terms, copyright and privacy. The original "Design and development — AlexKnew" link is replaced by that card.
- Placeholder artist names in the built-in defaults are translated ("Artysta 1" → "Artist 1").

Everything else is the original source: layout, CSS, animations, fonts, images, video, the intro loader, the studio panel and every `api/` function.

## The studio panel

`/#panel` opens the password-protected studio panel. It needs `ADMIN_PASSWORD` plus Upstash Redis and Blob connected to the Vercel project. Without them the public site still renders: `/api/state` returns the built-in defaults, and the panel reports that no password is set.

## Run locally

```sh
python3 -m http.server 8080
# open http://localhost:8080/index.html
```

The `api/` routes need Vercel (`vercel dev`) to run; the page falls back to its built-in defaults without them.

## Deploy

Vercel, framework preset **Other**, no build step, no environment variables needed for the public site. For the panel: Upstash for Redis (free plan) and Blob connected to the project, plus an `ADMIN_PASSWORD` environment variable.

## Media and fonts

All images and the single video are the original repository's files (2.1 MB). Fonts: Grenze Gotisch, Oranienbaum and Zubi Sans, with the OFL licence file kept in `fonts/`.
