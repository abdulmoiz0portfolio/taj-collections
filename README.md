# TAJ LEATHERS / TAJ COLLECTIONS

Static e-commerce website for TAJ LEATHERS — handcrafted leather belts and wallets, made in Pakistan.

Live site: https://tajleathers.pk

## Stack

- Plain HTML + Tailwind CSS (prebuilt `assets/css/styles.css`)
- Vanilla JS store: `assets/js/products.js` (catalog), `store.js` (cart, promos, WhatsApp checkout), `app.js` (search, cart drawer, quick view)
- No backend. Orders go through WhatsApp (+92 314 8253657). Cart, wishlist, reviews and orders live in the visitor’s browser (localStorage).

## Pages

- `index.html` — home, bestsellers, testimonials
- `leathers.html` — shop all, `category.html` — belts / wallets, `product.html` — product detail
- `cart.html`, `checkout.html`, `track.html`, `wishlist.html`
- `about.html`, `contact.html`, `shipping.html`, `returns.html`, `privacy.html`, `terms.html`

## Notes

- Shipping is free on all orders across Pakistan.
- Karachi delivery within 48 hours, otherwise delivery is free. Rest of Pakistan: 3–5 working days.
- Promo codes: `WELCOME10` (10% off), `FLAT500` (Rs 500 off on orders over Rs 5,000).
- `sitemap.xml` and `robots.txt` are in the repo root for SEO.

## Deploy

Static site — serve the repo root as-is.
