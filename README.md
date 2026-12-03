# Faithism

Website for **The Faithist Manifesto**, first published September 28, 2013 by Freon Bale.

A plain static site (HTML + CSS, no build step), ready for GitHub Pages.

- `index.html`: home page (core ideas, ways of believing, "a wrapper for every faith")
- `manifesto.html`: the full manifesto
- `style.css`: shared styles

## Hosting on Cloudflare

The site is served by Cloudflare Workers (static assets), configured in `wrangler.jsonc`.
Files listed in `.assetsignore` are not published.

One-time setup: in the Cloudflare dashboard, go to **Workers & Pages → Create → Import a repository**,
pick `Subspacing/faithism`, leave the build command empty, and deploy. After that, every push to `main` redeploys.

To use your own domain, open the Worker's **Settings → Domains & Routes → Add → Custom domain**.
