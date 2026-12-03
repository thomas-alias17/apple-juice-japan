# apple-juice-japan

Data for [applejuicejapan.com](https://www.applejuicejapan.com): farm-direct, 100% straight, additive-free Japanese apple juice.

## How it works

When the page changes (on every push to `main`):

1. Cloudflare Workers Builds, connected to this repo, runs `npx wrangler deploy`.
2. `wrangler.jsonc` tells it to upload only the `site/` folder (`site/index.html`) to the `apple-juice-japan` Worker.
3. Cloudflare keeps that copy and serves it at `www.applejuicejapan.com`. The bare domain redirects to `www`.
4. `www.applejuicejapan.com/ja/` serves the same file (`site/_redirects`); the page shows Japanese when the address starts with `/ja/`.

When someone opens the site:

1. The browser gets `index.html` from Cloudflare (the copy uploaded at the last deploy, not read from GitHub).
2. A script in the page fetches `data.json` directly from GitHub (`raw.githubusercontent.com/.../main/data.json`).
3. The script builds the table from that data in the browser.

When the listings change:

1. Daily and weekly Claude routines update `data.json` and push it to `main`.
2. Visitors see the new data within about 5 minutes (GitHub's raw file cache). No Cloudflare deploy is needed for data.

## Disclaimer

- This is an independent, non-commercial personal list for comparison purposes only. It is not a shop, sells nothing, and earns nothing (no ads, no affiliate links).
- It is not affiliated with, endorsed by, or sponsored by any farm, shop or marketplace listed. Names and trademarks belong to their owners and are used only to identify the sellers.
- Prices, stock, shipping fees, ingredients and other details are collected from the sellers' public pages, partly by automated checks, and may be outdated or wrong. Always confirm on the seller's own page before buying. All purchases are between you and the seller.
- The information is provided as-is, without any warranty. The author accepts no liability for any loss or damage arising from its use.
- Sellers who want a listing corrected or removed can open an issue in this repository; it will be handled promptly.

## 免責事項

- 本リポジトリは、比較のみを目的とした個人による非営利の一覧です。販売は行っておらず、収益も得ていません（広告・アフィリエイトなし）。
- 掲載している農園・店舗・モールとは一切関係がなく、承認・協賛を受けたものではありません。名称・商標は各権利者に帰属し、販売者を特定する目的でのみ使用しています。
- 価格・在庫・送料・原材料などの情報は、各販売者の公開ページから（一部自動で）収集したもので、古い・誤っている場合があります。購入前に必ず販売者のページでご確認ください。購入に関する取引はすべてお客様と販売者の間で行われます。
- 掲載情報は現状のまま提供され、いかなる保証もいたしません。本情報の利用により生じた損害について、作成者は一切の責任を負いません。
- 掲載内容の修正・削除をご希望の販売者様は、本リポジトリの Issue からご連絡ください。速やかに対応いたします。
