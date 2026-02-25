# AGENTS.md

## Cursor Cloud specific instructions

This is a **zero-dependency static website** (plain HTML/CSS/JS) with no build step, no package manager, and no backend. All site content lives in the `public/` directory.

### Running the dev server

```bash
python3 -m http.server 8000 --directory public
```

The site is then available at `http://localhost:8000/`. All four pages (`index.html`, `medical.html`, `legal.html`, `investment.html`) are served from `public/`.

### Lint / Test / Build

- **No linter** is configured; there is no `package.json` or linting tool.
- **No automated tests** exist in this repository.
- **No build step** is required (`public/` is served as-is).

### Deployment

Deployment configs exist for Netlify (`netlify.toml`), Vercel (`vercel.json`), Cloudflare Pages (`cloudflare-pages.json`), and GitHub Pages (`.github/workflows/deploy.yml`). See `DEPLOYMENT_GUIDE.md` for details.
