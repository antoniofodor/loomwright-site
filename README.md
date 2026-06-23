# loomwright-site

Public static site for **Loomwright** — the landing page + privacy policy used for
Etsy commercial-access approval. Served via GitHub Pages.

- `index.html` — landing page
- `privacy.html` — privacy policy
- `styles.css` — styles

The application code lives in a separate **private** repo. This repo holds nothing
sensitive — only the public marketing/approval page.

## Deploy

Pushes to `main` deploy automatically via `.github/workflows/pages.yml`.
One-time setup: repo Settings → Pages → Source = **GitHub Actions**.

## Edit

Change the HTML/CSS and push; brand is "Loomwright", contact is
`newageclothingsupport@gmail.com`.
