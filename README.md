# Zero Sugar — OrderBase storefront

Guilt-free treats, zero sugar.

Generated with **OrderBase Generator** from the OrderBase storefront template. Plain
**HTML + CSS + vanilla JS**: no build step, no framework. Every page is a standalone
`.html` file you can open locally or drop on any static host (S3, Netlify, Cloudflare Pages, nginx…).

## Quick start

```bash
node serve.js          # → http://127.0.0.1:8899  (any static server works)
```

Start at `index.html`, or open `pages.html` for a map of every page.

## Brand

| Token | Value | Used for |
|---|---|---|
| Primary (`--brand`) | `#D6336C` | Buttons, links, focus, highlights |
| Secondary (`--accent`) | `#6EC6C1` | Badges, ratings, decoration |
| Text (`--ink`) | `#1D1B26` | Body text and headings |
| Price (`--price`) | `#1E3A78` | Prices on cards, product page, cart |

Theme **Boutique** — `nav: centered` · `hero: pop` · `card: minimal` · `filters: drawer` · `cats: tiles` · `about: pop` · `nutrition: table` · `dots: numbers` · `flash: off` · `overlay: on` · `stickers: on` · `claims: on` · `panel: on` · `floaties: off` · `promos: off` · `features: off` · `story: on` · `brandicons: on` · mode `light`.
Fonts: English `Black Han Sans + Outfit` · Arabic `Cairo` · eyebrow `Caveat (handwritten)`.
Change any of these in the `DEFAULT` block of `assets/theme.js`.

## Project structure

```
zero-sugar/
├── index.html … (32 pages)
├── assets/
│   ├── store.js        ← this store's data: config, categories, products, banners
│   ├── store-media.js  ← puts product / banner images into the placeholders
│   ├── app.js          ← template engine: shell, cart, checkout, account (reads store.js)
│   ├── theme.js        ← brand colours + layout (DEFAULT block)
│   ├── styles.css      ← tokens on top; every rule uses tokens
│   └── logo.*          ← store logo
├── images/
│   ├── products/       ← one file per product image
│   ├── banners/        ← hero + promo banners
│   └── brand/          ← about / content imagery
├── docs/               ← brand brief + the files you uploaded
└── serve.js            ← zero-dependency static server
```

## Catalogue

207 products in 10 categories live in `assets/store.js`.
Add or edit products there; ids (`p01`, `p02`…) are used by links such as `product.html?id=p01`.
A product with `sizes` or `colors` is *variable* (its card opens the product page); anything else adds straight to the cart.

## Before launch — demo data to replace

- Ratings and review counts on products (generated placeholders)
- Customer reviews on the home and product pages
- Demo orders, wallet history, vouchers and loyalty tiers (assets/app.js → ORDERS, VOUCHERS, TIERS)
- Delivery zones (assets/app.js → GEO, GEO_POINTS); branches come from the project
- About page stats and values, FAQs, terms, privacy and returns copy
- Promo codes WELCOME10 / SAVE50 / VIP20 (assets/app.js → PROMO_CODES)

Wire these demo-only spots to your backend: form submits (`data-demo-form`), card fields,
promo validation, store and slot availability, auth/OTP.

## House rules

1. Every colour is a token. Never hard-code a hex below the TOKENS block.
2. Selected state = ink border, not the brand colour.
3. The brand colour means action. Success and error colours never re-theme.
4. Unavailable ≠ hidden: dim it and say why.
5. Sticky elements need `overflow: clip` on ancestors, never `hidden`.
