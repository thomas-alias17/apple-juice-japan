# Apple Juice Japan

Personal comparison site for farm-direct, 100% straight (ストレート), additive-free (no added vitamin C / 酸化防止剤) Japanese apple juice, with Tokyo shipping costs. Live at https://www.applejuicejapan.com.

## Core values (apply to every change)

- **Secure:** public repo, so no secrets, tokens, personal data or contact details in any file. Never bypass bot protection.
- **No user latency:** the page makes one request (data.json) and renders; no extra libraries, fonts, trackers or API calls at view time.
- **Low cost:** free hosting only (GitHub, Cloudflare free plan) and one Claude Pro plan. Routines stay small (fixed 12 listings per daily run); never propose a paid service or a bigger plan.
- **No overengineering:** smallest change that works. No build step, framework, backend, database or new config unless it is the only way. Do not add features, flags or fallbacks nobody asked for.

## How it fits together

- `data.json`: all listings. The only file that changes day to day. Format and field rules are in the SHARED RULES section of `routine-daily.txt`.
- `site/index.html`: the page. A Cloudflare Worker named `apple-juice-japan` (free plan, Git-connected to this repo) deploys the `site/` folder as static assets on every push to `main` (deploy command `npx wrangler deploy`, folder set in `wrangler.jsonc`). Only files in `site/` are published. `/ja/` serves the same page in Japanese: `site/_redirects` proxies it to `/`, the page picks the language from the URL path, and `site/_headers` sets a self canonical for `/` and `/ja/` (both pages list each other with hreflang). The page fetches `data.json` from `https://raw.githubusercontent.com/thomas-alias17/apple-juice-japan/main/data.json` on every visit, so a commit to `main` updates the listings within about 5 minutes (GitHub raw cache).
- Domain: Cloudflare DNS. `www` is a custom domain of the `apple-juice-japan` Worker; the bare domain is a proxied A record to 192.0.2.1 with a Redirect Rule to `https://www.applejuicejapan.com/${1}` and Always Use HTTPS on.

## Routines (claude.ai, thomas.alias17 account, Sonnet, environment with Full network access)

- Daily 08:33 JST, prompt in `routine-daily.txt`: fully re-checks the 12 listings with the oldest `verified` date (null first), fixes fields, deletes dead listings, pushes to `main`.
- Weekly, prompt in `routine-weekly.txt`: searches for new growers by prefecture, verifies each against its own page, pushes to `main`.
- Each routine's settings hold only a one-line prompt telling it to follow its file at the repo root, so editing the file and pushing to `main` changes the routine. No pasting needed.

## Rules

- Never use the em dash character anywhere.
- English fields contain no Japanese except shop or company names. No contact details anywhere.
- Never bypass bot protection (403, 429, captcha). STORES shops (*.stores.jp, kaneshige.shop) block all automated access; their listings keep `verified: null`.
- Variety names must exist in the `vars` map in `site/index.html` (English to Japanese). Adding a new variety needs that map updated.

## Changing the page

Edit `site/index.html`, test it locally against `data.json`, commit and push to `main`. The Worker deploys it.
