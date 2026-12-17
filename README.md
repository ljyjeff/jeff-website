# jeff-website

Source files for [mistimed.ljyjeff.com](https://mistimed.ljyjeff.com), plain HTML and one CSS
file served by GitHub Pages with no build step.

| Page | Path | Used for |
|---|---|---|
| Landing (coming soon) | `index.html` | `mistimed.ljyjeff.com`, and Mistimed's marketing URL |
| Mistimed privacy policy | `privacy.html` | App Store Connect Privacy Policy URL |
| Mistimed support | `support.html` | App Store Connect Support URL |

`style.css` holds the colours from Mistimed's design tokens (light and dark).
`CNAME` tells GitHub Pages the custom domain.

The App Store links to the privacy and support URLs, so keep those paths
stable.

## Hosting setup (once)

1. In GitHub, open **Settings**, then **Pages**, then **Build and deployment**, and set **Source** to **Deploy from a branch**, branch `main`, folder `/ (root)`. GitHub reads the custom domain from `CNAME`.
2. In Cloudflare DNS for `ljyjeff.com`, add a DNS-only `CNAME` record for `mistimed` pointing to `ljyjeff.github.io`.
3. Once the DNS check passes in **Settings** then **Pages**, select **Enforce HTTPS**.
4. Optional: verify `ljyjeff.com` under your GitHub account's **Settings** then **Pages** so no other account can claim a subdomain.
