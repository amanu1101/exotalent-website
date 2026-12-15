# exotalent-website

Source for [www.exotalentafrica.com](https://www.exotalentafrica.com), hosted on cPanel.

## Structure

```
public_html/        Everything in here is copied to the live site
  index.html        The whole site: one page with its CSS and JS inline
  favicon.svg
  assets/images/    Logo mark SVGs (photos still load from the old B12 CDN)
  assets/js/        Vendored libraries: three.js subset (3D hero) and Lenis (smooth scroll)
brand/              Official brand guideline PDF (not deployed)
.cpanel.yml         Deploy instructions for cPanel Git Version Control
```

See [BRAND.md](BRAND.md) for colours, type, spacing, buttons and tone.

## Preview

Every push to `main` deploys to https://exotalent.vercel.app via Vercel (root directory: `public_html`).

## Deploying to cPanel (manual, later)

1. Push changes to `main` on GitHub.
2. In cPanel, open **Git Version Control**, choose this repository, then **Manage → Pull or Deploy**.
3. Click **Update from Remote**, then **Deploy HEAD Commit**.

cPanel runs `.cpanel.yml`, which copies `public_html/` into the account's live `public_html` folder.
Before the first deploy, set `CPANEL_USER` in `.cpanel.yml` to your cPanel username.
