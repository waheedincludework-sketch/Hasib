# FreshBasket — Fresh Food Marketplace

A full-stack farm-to-table fresh food marketplace built with **Node.js (v26+)**, **`node:sqlite`**, and a **modular ES6 web application** — requiring zero external runtime dependencies.

## Features
- **Full REST API & SQLite Persistence** (`server/app.js`, `server/db.js`): Products, categories, partner farms, guest-to-user cart merging, stock-validated transactional checkout, verified customer reviews, promo codes (`FRESH15`, `HARVEST10`), and newsletter dispatch subscriptions.
- **Role-Based Auth** (`server/auth.js`): `scrypt` password hashing and HMAC-SHA256 bearer tokens with customer and vendor roles.
- **Interactive Marketplace UI** (`client/`): Live search, aisle & farm filters, organic-only toggle, price/rating sorting, product detail modal with harvest window & reviews, slide-over basket drawer with ৳2,000 free-delivery progress bar, delivery-window checkout, order history tracking, and a Farm Vendor Hub for publishing new listings, restocking inventory, and advancing order fulfillment statuses. All prices are in **BDT (৳)** across 26 seeded fresh food products.

## Running Locally

```bash
node server/index.js
```

Then open `http://127.0.0.1:3001` in your browser.

## Running Tests

```bash
node --test server/tests/api.test.js
```

## Demo Accounts
- **Customer:** `claire@freshbasket.local` / `fresh1234`
- **Farm Vendor:** `vendor@freshbasket.local` / `fresh1234`
