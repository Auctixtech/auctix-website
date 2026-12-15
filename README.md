# auctix.com

Marketing site for Auctix LLC's two products: **Auctix Family** (household finance, app at family.auctix.com) and **Auctix Business** (the Auctix Business platform for organizations, app at app.auctixtech.com). Plain static HTML, CSS and a little JavaScript: no build step, no dependencies.

## Pages

| URL | File |
|---|---|
| `/` | `index.html` (umbrella home: the problems we solve, the two products, shared promises) |
| `/home-solutions` | `home-solutions.html` (Auctix Family; `/family` and `/home` redirect here) |
| `/business-solutions` | `business-solutions.html` (Auctix Business: platform, editions, IT services; `/business` redirects here) |
| `/nonprofits` | `nonprofits.html` |
| `/pricing` | `pricing.html` |
| `/demo` | `demo.html` (Auctix Business interactive click-through demo with sample data; one self-contained file) |
| `/family-demo` | `family-demo.html` (Auctix Family interactive demo: the Carter Family, guided tour; one self-contained file, also published as https://claude.ai/artifact/1hkJJkvpJcwVPecrchv3kt; keep the two in sync) |
| `/get-started` | `get-started.html` (three-step lead form, `assets/js/get-started.js`) |
| any unknown URL | `404.html` |

Shared styles are in `assets/css/site.css` (brand: navy #191B53, royal #0D459F, light blue #7FA3E0, Manrope). Logos, favicon, app icon and the social share image (`og-image.png`, 1200×630) are in `assets/img/`.

## Hosting

Works as-is on Cloudflare (Workers or Pages) or Vercel, with clean URLs (`/pricing` serves `pricing.html`):

- **Cloudflare Workers (current setup):** the repo is connected to a Worker with Workers Builds, which runs `npx wrangler deploy` on every push to `main`. `wrangler.jsonc` serves the repo as static assets (clean URLs, `404.html` for unknown paths); `.assetsignore` keeps the README and config files from being published. `_headers` and `_redirects` apply here too. The `name` in `wrangler.jsonc` must match the Worker's name in the Cloudflare dashboard.
- **Cloudflare Pages:** connect this repo, framework preset "None", build command empty, output directory `/`. `_headers` sets security and cache headers; `_redirects` sends `/privacy` and `/privacy-policy` to the app's privacy policy.
- **Vercel:** import the repo with no framework and no build command. `vercel.json` turns on clean URLs and the same redirects.

The site is served at `auctix.com`; canonical links and the sitemap use it. `app.auctixtech.com` (Auctix Business) and `family.auctix.com` (Auctix Family) are separate apps and are unaffected.

## The Get started form

The form posts JSON to the address in `data-endpoint` on `<form id="gs-form">` in `get-started.html`. It's empty until the Auctix Business web-form endpoint exists (planned in the `auctix-business` repo: it creates a contact, an opportunity, a note with the answers and a follow-up task in the Auctix organization, and emails info@auctixtech.com). While it's empty, or if the request fails, visitors still see their summary plus an "Email these answers to Auctix" button with everything filled in.

Fields sent: name, email, phone, organization, org_type, team_size, tools[], accounting, monthly_spend, admin_hours, goals[], time_back, timeline, plan_interest, recommended_plan, recommended_price, page, website (honeypot: must be empty), elapsed_ms.

## Editing

Edit the HTML directly; every page carries its own copy of the same header and footer (the header's Sign in menu links to both apps; `assets/js/nav.js` closes it). When you change one, change them all.

Auctix Family prices are shown in `home-solutions.html` and `pricing.html` (Starter $49/yr or $5.99/mo, Family $99/yr or $9.99/mo, Pro $169/yr, as of Dec 15, 2026). The Family app reads its prices from Stripe, so update these pages whenever the Stripe prices change. The demo is one file, `demo.html`: its screens, sample data and guided tours are all in the script at the bottom. The same file is also published as a Claude artifact (https://claude.ai/artifact/1sTEfjhdrLTn3L3Vum1nkX); keep the two in sync. When prices change, update `pricing.html`, the plan summary in `nonprofits.html` and `recommend()` in `assets/js/get-started.js`.
