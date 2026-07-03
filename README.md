# Abyss Motion — Cloudflare Pages Deployment

This is a static site (single `index.html`, inline CSS/JS, Three.js + Google
Fonts loaded from CDN). No build step or Node server is required — Cloudflare
Pages just serves the files as-is.

## Before you deploy — add your media files

The HTML references assets that were **not** part of the upload. Drop your
real files into these folders (matching filenames exactly) before deploying:

`assets/images/`
- `logo.png`
- `og-cover.jpg`
- `abyss.jpg`

`assets/videos/`
- `hero-bg.mp4`
- `showreel.mp4`
- `ai-visual-stories.mp4`
- `animated-series.mp4`
- `fantasy-adventures.mp4`
- `historical-stories.mp4`
- `romance-dramas.mp4`
- `science-fiction.mp4`

The site still works without them — video/image elements just show their
empty/fallback states — but they should be added for the real experience.

## Deploy on Cloudflare Pages

**Option A — Dashboard upload (fastest, no Git):**
1. Cloudflare dashboard → Workers & Pages → Create → Pages → **Upload assets**
2. Upload this entire folder (or drag the unzipped folder in)
3. Project name → Deploy

**Option B — Wrangler CLI:**
```bash
npm install -g wrangler
wrangler login
wrangler pages deploy . --project-name=abyss-motion
```

**Option C — Git integration:**
Push this folder to a GitHub/GitLab repo, then connect it in
Workers & Pages → Create → Pages → Connect to Git.
- Build command: (leave blank)
- Build output directory: `/`

## Files included
- `index.html` — the site
- `_headers` — Cloudflare Pages caching + security headers
- `robots.txt` — basic crawler config
- `assets/images/`, `assets/videos/` — empty folders, add your media here
