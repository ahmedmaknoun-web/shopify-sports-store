# APEX Sports — Shopify-Style Sports Retail Store Demo

**Basic setup package: $500**

A polished English demo storefront for a sports retail brand, ready to present to the client before building the live Shopify store.

## Live demo features

- Hero section with seasonal campaign, trust stats and real athlete photo
- Shop by category: Running, Training, Outdoor, Team Sports
- **12 products** with prices, sale prices, ratings, reviews, badges and stock levels
- Real photos for hero, categories and all 12 products, embedded in the single file
- Live **search**, category **filter** (cards, chips and dropdown) and **sorting**
  (featured, price low→high, price high→low, top rated, name)
- **Product modal** with description, size selector, quantity, stock warning and wishlist
- **Wishlist** with heart toggles and a wishlist-only view
- **Cart drawer** with size variants, quantity controls, remove, and persistent storage
- Promo code demo: `SPORT10` = 10% off
- Totals: subtotal, discount, shipping (free over $150, otherwise $12),
  estimated 8% tax, grand total, free-shipping progress message
- **Checkout form demo** with validation and an order-confirmation screen with order code
- Newsletter signup with validation, toast notifications, sticky header
- Fully responsive (desktop → tablet → phone), animations, keyboard Escape to close
- Cart and wishlist survive page reloads via `localStorage`
- Single self-contained HTML file — no external assets, fonts, CDNs or trackers

## How to try it

Open `index.html` in any browser. Try:

1. Search “shoes”, filter by Running, sort by price.
2. Open a product, choose a size and quantity, add to cart.
3. In the cart, apply promo code `SPORT10`.
4. Checkout with any name/email/address to see the confirmation.

## $500 basic Shopify setup — what is included

- Shopify store setup and theme configuration based on this design direction
- Homepage: hero, categories, best sellers, trust/features, newsletter
- Up to 12 products added with variants (sizes), prices and collections
- Cart, discount code, shipping rule (free over $150) and tax settings configured
- Checkout enabled with the client's payment provider
- Mobile-responsive polish and basic SEO titles/descriptions
- Handover walkthrough so the client can add products and manage orders

## Honest Shopify transfer notes

- This file is a **front-end demo/prototype**, not a Shopify theme. The live store
  is rebuilt inside Shopify (theme sections + Liquid) so products, orders, payments,
  inventory and emails are managed by Shopify itself.
- Demo photos are embedded for presentation. The client should supply licensed
  product photography before launch.
- Real payments require the client's own Shopify plan and payment account
  (Shopify Payments / PayPal / local gateway). No payment details are handled
  by this demo, and the demo checkout never charges anyone.
- Shipping rates, taxes and return policy in the demo are examples and must be
  confirmed with the client's real business rules before launch.
- Custom features beyond the basic setup (subscriptions, loyalty points, advanced
  filters, multi-language/multi-currency, custom apps) are quoted separately.

## Possible add-ons

- Real product photo package / image cleanup — from $80
- Extra products or collections (per 20 products) — $50
- Multi-language store (EN/AR/FR) — $120
- Email marketing setup (welcome + abandoned cart) — $90
- Custom domain, analytics and Search Console setup — $60

## Technical notes

- Vanilla HTML/CSS/JavaScript, zero dependencies
- XSS-safe rendering (all dynamic text escaped), corrupted `localStorage`
  data is sanitized instead of crashing the store
- QA: JS syntax checked, cart/promo/totals/search/filter/sort/wishlist/checkout
  logic tested, duplicate/missing element IDs audited
