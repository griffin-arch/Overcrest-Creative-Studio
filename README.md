[README.md](https://github.com/user-attachments/files/27614030/README.md)
# OverCrest Landing Site

One-page landing for OverCrest. Static HTML + Tailwind via CDN. Designed to be deployed in ~10 minutes.

## File structure

```
2026-05-11-overcrest-site/
├── index.html       ← The site. Single file, all-inclusive.
├── README.md        ← This file.
└── assets/          ← Drop your IG screenshots, meetup photos, real logo here.
```

## Preview locally (30 seconds)

Just double-click `index.html` and it opens in your browser. That's it — no build step, no server. Everything loads from CDNs (Tailwind, Google Fonts).

Or, if you want to serve it properly:

```bash
cd "/Users/GriffinBlanchard/Documents/Marketing Company Agent /output/2026-05-11-overcrest-site"
python3 -m http.server 8000
# Open http://localhost:8000
```

## Deploy to Vercel (free, ~5 min)

**Option A — Drag-and-drop (fastest, no account-setup hell):**

1. Go to [vercel.com/new](https://vercel.com/new)
2. Sign in (GitHub account is easiest)
3. Click "Browse" and select the entire `2026-05-11-overcrest-site/` folder
4. Hit "Deploy"
5. You'll get a `your-project-name.vercel.app` URL in ~30 seconds

**Option B — Via Vercel CLI:**

```bash
npm i -g vercel
cd "/Users/GriffinBlanchard/Documents/Marketing Company Agent /output/2026-05-11-overcrest-site"
vercel
# Follow the prompts. Defaults are fine.
```

**Custom domain:**

Once deployed, go to your Vercel project → Settings → Domains → Add your domain (e.g., `overcrest.com`). Vercel walks you through DNS setup. ~5 min.

## Deploy to Netlify (alternative)

1. Go to [app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag the entire `2026-05-11-overcrest-site/` folder onto the page
3. Done.

## What to swap in before going live

### The 4 community photos (already in place)

| Filename | Photo | Position |
|---|---|---|
| `assets/meet-hero.jpg` | Aerial supercar plaza meet | **Full-width hero** (scale shot) |
| `assets/meet-lot.jpg` | Wide outdoor sports car meet, classics + Ferraris under palms | Grid left |
| `assets/meet-exotics.png` | Supercar parking lot meet, Lamborghinis + McLarens in California hills | Grid middle |
| `assets/meet-street.jpg` | Urban street cars-and-coffee with silver 911 + city skyline | Grid right |

Layout: full-width hero on top + 3-across grid below. To swap any photo, just replace the file in `assets/` with the same name.

**Optimization tip:** Before dropping them in, run each through [squoosh.app](https://squoosh.app) and target ~300KB per image (WebP if you want the smallest files, JPG for max compatibility). Originals at 2300×1500 are unnecessarily large for web.

### Required: a couple of text fields

1. **Instagram handle** — currently shows `@overcrest` in the CTA section. Update to your actual handle once the account is live. Find it: search for `@overcrest` in `index.html`.

2. **Email link** — currently set to `griffin@thegridsociety.com`. Change in two places if you're using a different address. Search for `griffin@thegridsociety.com`.

### About the growth chart

The Proof section now uses a **custom SVG growth chart** showing the 5K → 200K trajectory over 18 months, with a peak-revenue annotation at month ~14. It's drawn in OverCrest's brand palette (cream / teal / glow) and matches the editorial visual language of the rest of the site.

This replaces the original "drop in your IG screenshot" plan. The reasons:
- Custom SVG looks designed, not screenshotted — signals craft (the site itself is part of your portfolio)
- Brand-aligned color and type
- Scales perfectly at any size, no image optimization needed
- The numbers are the documented case-study data from CLAUDE.md

If you ever want to swap in a *real* Meta Business Suite screenshot later, find the `<svg viewBox="0 0 600 340"` block in `index.html` and replace it with an `<img src="assets/ig-growth.png">`. But honestly — the designed chart is stronger.

### Optional polish (when you have time):

- **Real logo file** — currently uses an inline SVG approximating the "cresting arc on circular mark" from CLAUDE.md. If you have the real logo as SVG or PNG, replace the `<svg>` block in the nav and footer. Search for `<!-- Cresting arc mark -->`.
- **Open Graph image** — for nice link previews when shared. Add `og-image.png` (1200×630) to `assets/` and add `<meta property="og:image" content="/assets/og-image.png" />` to `<head>`.
- **Favicon** — drop `favicon.ico` (or `favicon.svg`) into the site root and Vercel auto-serves it.
- **Calendly link** — currently the CTA is a `mailto:` link. If you want a booking link instead, replace `href="mailto:..."` in the audit section with your Calendly URL.

## Design system reference

Everything matches the brand spec in `CLAUDE.md`:

| Element | Value |
|---|---|
| Cream (background) | `#FFFCF3` |
| Cream-2 (soft section bg) | `#F7F1E1` |
| Teal (primary accent) | `#086572` |
| Teal dark (hover) | `#054952` |
| Glow (highlight) | `#6FE3B0` |
| Ink (type, primary) | `#1A1410` |
| Ink-soft (secondary) | `#3A3530` |
| Serif (headlines) | Fraunces (italic emphasis on key words) |
| Sans (body) | Geist |
| Mono (labels) | JetBrains Mono |

Adjust in `<script>tailwind.config = ...</script>` at the top of `index.html`.

## Why this design works for the "1 client" problem

Three deliberate moves baked into the design:

1. **Lead with the numbers, not the client count.** The hero shows `5K → 200K`, `18 months`, `4M+`, `$70K/mo` in a number bar before the visitor reads anything else. The proof is the result, not the headcount.

2. **Frame the ICP as selectivity.** The "Who we work with" section explicitly says "we're not for everyone — that's the point." It lists what you do AND what you don't. Selective beats new.

3. **The site itself is a portfolio piece.** Cream-and-teal editorial palette, Fraunces italics, mono labels — the visual quality of the site IS evidence of taste. Boring agency sites get dismissed; this one signals craft.

## Performance notes

- **Tailwind via CDN** is used for shipping speed. For production you'd typically purge unused styles via the Tailwind CLI, which would cut CSS by ~95%. For a single landing page on Vercel's edge network, this is not a real problem — initial load is still well under 2s.
- **Google Fonts** are loaded with `display=swap` for fast first paint.
- **No images yet** means total page weight is < 100KB. Once you drop in the real screenshots/photos, optimize them via [squoosh.app](https://squoosh.app) (target: < 300KB each, WebP or AVIF if possible).

## When to rebuild this from scratch

This is a v1 ship. Reasonable triggers to invest in a v2:
- You hit 10+ paying clients and want a logos strip + multi-case-study section
- You want Webflow/Framer for CMS-style updating without code
- You want a blog or content section

Until then, this v1 carries you. Update copy via `index.html` edits as the business evolves.
