# me.yusufbeytekin.codes

Static profile page served with GitHub Pages.

- `index.html`: the page (moved from the claude.ai artifact, Nov 2026)
- `images/`: photos and project screenshots (metadata stripped)
- `CNAME`: custom domain for GitHub Pages

## Setup checklist

1. Upload `index.html`, `CNAME` and `images/` to the repository root (branch `main`).
2. Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)`.
3. Cloudflare DNS: `CNAME  me  →  yusuf3662.github.io`, proxy **off** (DNS only, grey cloud).
4. When the certificate is ready, tick **Enforce HTTPS** in Settings → Pages.
5. Cloudflare → Web Analytics → add `me.yusufbeytekin.codes` → paste the JS snippet where the
   `Cloudflare Web Analytics` comment sits in `<head>` of `index.html`.
