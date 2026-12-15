# Albion Peptides

Educational peptide reference site with U-100 reconstitution calculators.

Live: <https://albionpeptide.com> (Cloudflare Worker `albion`, static assets only)

## Why this project was rebuilt

The original Astro source lived uncommitted in `Documents\Default Project`. Another
project (Privfort) was later developed in that same folder and replaced the files, so
the Albion source was lost. The live Cloudflare deployment (worker `albion`, version
`e0e0dfd7`) was the only remaining copy.

This project was reconstructed from that live output on 2026-12-15:

- 31 pages restored (home, about, FAQ, contact, privacy, 12 blog posts, blog index,
  main calculator and 12 peptide calculators)
- all images, fonts, CSS and the sitemap restored
- page text, titles, meta descriptions and JSON-LD verified identical to the live site

## Structure

| Path | Contents |
|---|---|
| `src/pages/` | One `.astro` file per page (page markup + copy) |
| `src/layouts/BaseLayout.astro` | Document shell, header/footer wiring |
| `src/components/BaseHead.astro` | Title, description, canonical, OG/Twitter, JSON-LD, styles |
| `src/components/Header.astro` / `Footer.astro` | Shared navigation |
| `src/data/schema/` | Per-page JSON-LD (FAQPage, Article, BlogPosting, WebPage) |
| `src/styles/` | Page-scoped CSS that was inlined in the original build |
| `public/_astro/` | Shared stylesheets, kept at their original hashed URLs |
| `public/images/` | Hero, laboratory, syringe and 12 vial images |

Calculator data (vial sizes, syringe marks, copy) and its script live inline in each
`src/pages/calculator/*.astro` / `calculator.astro` page, exactly as rendered.

## Commands

```powershell
npm install
npm run dev        # http://localhost:4321
npm run build      # -> dist/
npx wrangler deploy
```

`wrangler.json` deploys `dist/` as an assets-only Worker named `albion` with the
custom domain `albionpeptide.com`; `workers_dev` is disabled.

## Notes

- JSON-LD is generated from the files in `src/data/schema/`; edit there and in the
  visible copy together.
- The footer previously rendered a literal `{SITE_TITLE}` in an image `alt`
  attribute; that is fixed to `Albion Peptides logo`.
- `og:image` still points at `/blog-placeholder-1.jpg`, which does not exist (it was
  already broken before the rebuild).
