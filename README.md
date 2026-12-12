# AI Assistance — website

Static website for the AI Assistance Android app (Google Play): home page, Privacy Policy, Terms of Use, `app-ads.txt` and a 404 page. Plain HTML + CSS, no build step.

```
index.html      home page
policies.html   Privacy Policy
terms.html      Terms of Use
app-ads.txt     ads.txt for apps
404.html        not-found page
assets/         style.css, icon.svg, img/
robots.txt
site.json       metadata used to generate the site
```

## Deploy

**Cloudflare Pages:** Workers & Pages → Create → Pages → Connect to Git → choose this repo. Framework preset **None**, build command empty, output directory `/`. Add your domain under Custom domains.

**Vercel:** Add New → Project → import this repo. Framework **Other**, no build command, output directory `.`. Add your domain under Settings → Domains.

## Store links

- `app-ads.txt` must be reachable at `https://<domain>/app-ads.txt`, and that domain must match the developer website declared on Google Play.
- Privacy Policy URL: `https://<domain>/policies.html`
- Data deletion URL (Google Play › Data safety): `https://<domain>/policies.html#delete-data`

When the Google Play link / package name or the site domain is known, update `site.json` and regenerate to add the download buttons, the `google-play-app` meta tag and `sitemap.xml`.
