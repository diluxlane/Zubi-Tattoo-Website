# ZUBI Tattoo — Tattoo studio website

A recreation of the ZUBI Tattoo studio website: a single-page studio site with a floating nav, a work gallery with lightbox, price list, artists, FAQ, and a studio panel that edits the site's content live in the page.

**Live:** https://zubi-tattoo-website-zyberlane.vercel.app

![Hero](screenshot-hero.png)

## Source and credit

- Original repository: [zubitattoostudio-sudo/ZubiTattoos](https://github.com/zubitattoostudio-sudo/ZubiTattoos), pinned at commit `a192ea484857a5aecb263a5b6fd25566b15e310e` (`main`, 2026-11-09).
- Inspired by AlexKnew.
- Recreated by Zyberlane. This is an independent concept project, not affiliated with, endorsed by or commissioned by ZUBI Tattoo or the original creator. The studio name, copy, photography, prices and contact details are kept from the original as part of the recreation.

## The studio panel is a front-end demo

The panel opens from the footer ("Studio panel") or `/#panel`. It is a demo with no password and no backend:

- it starts from the site's own built-in content and shows it as editable data (artists, works, free designs, texts, prices, contacts, images);
- every change re-renders the page immediately, for the length of the session;
- a booking made through the booking sheet appears in the panel's bookings tab and in "My bookings";
- "Reset demo data" restores the starting content;
- nothing is saved: no database, no blob storage, no environment variables, no server storage of any kind.

## What changed from the original

- **English only.** The Polish, Ukrainian and Russian interface versions are gone: the four-language dictionary keeps English, the panel's language tabs collapse to EN, and the panel's per-language text fields read and write plain strings.
- **Language switcher removed** from the header, the header menu and the mobile menu sheet, with its JavaScript (popover placement, `localStorage`, `?lang=` handling) and its markup. The page renders in English and sets `lang="en"`.
- **Head metadata in English:** title, description, Open Graph, `og:locale` `en_GB` and `knowsLanguage: ["en"]`. The `hreflang` alternates are dropped. `seoTitle`/`seoDesc` still come from the original's English panel dictionary.
- `robots.txt` and `sitemap.xml` point at this deployment instead of `zubitattoo.com`.
- **Footer credits** follow the Zyberlane pattern: "Presented by Zyberlane" linking to zyberlane.com, plus a small "i" that opens a credits card with the concept note, "Inspired by AlexKnew", terms, copyright and privacy. The original "Design and development — AlexKnew" link is replaced by that card.
- **Server removed.** The original `api/` functions (state, admin, upload, stats), the Redis/Blob dependency and the `ADMIN_PASSWORD` gate are gone; the panel runs entirely in the page against a local demo store. The anonymous statistics beacon and the panel's server-only stats and backup tabs are removed with them.
- **Vercel Web Analytics tags removed**, so the page makes no request to `/_vercel/insights/`.
- Placeholder artist names in the built-in defaults are translated ("Artysta 1" → "Artist 1").

Everything else is the original source: layout, CSS, animations, fonts, images, video, the intro loader, the gallery, the booking flow, the price list, the FAQ and the footer.

## Run locally

```sh
python3 -m http.server 8080
# open http://localhost:8080/index.html
```

No build step, no dependencies, no environment variables.

## Deploy

Vercel, framework preset **Other**, no build step, nothing to configure.

## Media and fonts

All images and the single video are the original repository's files (2.1 MB). Fonts: Grenze Gotisch, Oranienbaum and Zubi Sans, with the OFL licence file kept in `fonts/`.
