# Adaly Velas

Landing page for **Adaly Velas** — handmade soy-wax candles. A single, lightweight
static page (no build step) linking to the catalog and Instagram.

## Structure

| File | Purpose |
| --- | --- |
| `index.html` | The entire site (HTML + inline CSS). |
| `logo.webp` | Logo shown on the page. |
| `og-image.png` | Image used for social link previews (Open Graph). |
| `favicon.png` | Browser tab icon. |
| `apple-touch-icon.png` | iOS home-screen icon (180×180). |
| `adaly-velas.pdf` | Product catalog (linked from the page). |

## Develop / preview locally

It's a static file, so just open `index.html` in a browser, or serve it:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy

Hosted on Vercel as a static site (no framework, no build command).

> **After deploying:** update `og:image` in `index.html` from the relative
> `og-image.png` to the full deployed URL (e.g.
> `https://<your-domain>/og-image.png`) so WhatsApp/Facebook link previews
> render the image.

## Editing

- **Brand color:** change `--brand-red` in the `<style>` block of `index.html`.
- **Links:** catalog, Instagram profile, and "Haz tu pedido" (Instagram DM) are
  in the `<nav class="links">` section near the bottom of `index.html`.
