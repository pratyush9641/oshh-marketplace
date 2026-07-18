# Oshh — Sexual Wellness Marketplace (Demo)

A Zepto/Blinkit-style marketplace demo for sexual wellness products — condoms,
lubricants, hygiene, books, couple's cards, toys and beginner kink items —
built with a Flipkart-style multi-vendor model.

**⚠️ Demo status:** front-end only, no backend. All data (sellers, products,
orders) is stored in the browser's `localStorage`, so it only works within a
single browser and does not sync across devices. No real payment is processed.
This is a working prototype / pitch demo, not a production store.

## Pages

| File | Who it's for | What it does |
|---|---|---|
| [`index.html`](index.html) | Customers | The storefront — search, categories, cart, checkout (COD/UPI/Card selection, no real payment). 18+ age gate on entry. |
| [`seller.html`](seller.html) | Vendors | Seller Hub — register a shop (phone + PIN), list products with photos, track orders and payout (after platform commission). |
| [`admin.html`](admin.html) | Platform owner | Admin panel — PIN-gated (`1234` by default). Approve/hide sellers & products, view all orders, set the commission %. |

## Before this becomes a real business

- **PIN "auth" is cosmetic** — it's plain JavaScript, visible to anyone who
  views the page source. Fine for a demo; not a real security boundary.
- **No backend = no real multi-device sync.** A real marketplace needs a
  server (recommended: WordPress + WooCommerce + Dokan for multi-vendor).
- **Payments:** Indian gateways (Razorpay/Cashfree/PayU) restrict adult
  products — sex toys/kink items are often rejected outright. Plan around
  Cash-on-Delivery via a courier aggregator (Shiprocket/Delhivery) as the
  backbone, with a gateway like CCAvenue attempted for prepaid orders.
- **Legal:** condoms/lubricants/wellness/books are unambiguously legal in
  India. Toys and kink items sit in a legal grey area (obscenity law) —
  keep presentation tasteful and health-focused, and get real legal advice
  before scaling that category.
- **Add an 18+ verification + privacy policy page**, GST registration, and a
  no-return policy on opened intimate/hygiene items before taking real orders.

## Run it locally

Just open `index.html` in a browser, or serve the folder with any static
server, e.g.:

```
python -m http.server 8080
```

— Built with Claude Code.
