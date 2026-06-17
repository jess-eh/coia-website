# Canadian Online Integrity Alliance — Website

A single-page static landing site for the Canadian Online Integrity Alliance (COIA).

- `index.html` — the full site (self-contained: HTML + CSS + a small inline script, no build step)
- `logo.svg` — the COIA monogram logo

## Deploy (Vercel)

This is a static site with **no build step**. On Vercel:

- **Framework Preset:** Other
- **Build Command:** *(leave empty)*
- **Output Directory:** `.` (root)

Vercel serves `index.html` automatically. Every push to `main` triggers a new deployment.

## Local preview

Open `index.html` in any browser, or run a simple static server:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```
