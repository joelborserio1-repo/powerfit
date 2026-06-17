# PowerFit Pilates

Marketing site for PowerFit Pilates — a boutique reformer studio in Mount Hutton, NSW.

The site is a single self-contained static page (`index.html`): all images are
inline base64 data URIs and fonts load from Google Fonts, so there is **no build
step** and no external assets to deploy.

## Deploying to Cloudflare Pages (Git integration)

This repo is set up for Cloudflare Pages' native Git integration. One-time setup
in the Cloudflare dashboard:

1. Go to **Cloudflare Dashboard → Workers & Pages → Create → Pages → Connect to Git**.
2. Select the `joelborserio1-repo/powerfit` repository.
3. Configure the build:
   - **Framework preset:** `None`
   - **Build command:** *(leave empty)*
   - **Build output directory:** `/` (the repo root)
4. Set the **Production branch** to whichever branch you want to be live
   (e.g. `main`, or the branch this file was pushed on).
5. **Save and Deploy.**

After this, every push to the production branch redeploys automatically. Pushes
to other branches create preview deployments.

### Files
- `index.html` — the entire site.
- `_headers` — Cloudflare Pages security & cache headers.
