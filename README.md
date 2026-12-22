# Checkout Hub PH

The app that started everything. I run a small frozen-goods business, and I was tracking sales in a notebook and losing track of stock constantly. No off-the-shelf tool worked the way my day runs, so I built my own. It's been managing the business ever since, and building it is what got me into full-stack development.

**Live:** [checkout-hub-ph.vercel.app](https://checkout-hub-ph.vercel.app)

![Inventory tab](.github/screenshots/inventory.png)

## What it does

One business manager for a small shop:

- **Home**: the day at a glance
- **POS**: punch in walk-in sales, apply a discount, park a sale and come back to it
- **Catalog**: a customer-facing product board you can export as an image or PDF
- **Orders & Customers**: order tracking from pending to paid to done
- **Products**: pricing, categories, photos and unit cost, plus an import that merges a supplier's price list without overwriting your own prices or stock
- **Inventory**: stock levels with low-stock and expiry alerts
- **Invoice**: sales invoices with printable receipts
- **Profits & Expenses**: what came in, what it cost, and what was spent
- **Reports & Settings**: CSV export, business details, JSON backup and restore

Stock and profit move together with each order, and deleting an order puts its stock back.

## How it's built

- **React 19** + **TypeScript**, built with **Vite**
- **Tailwind CSS v4** and **Framer Motion** for the interface
- **Dexie** (IndexedDB) for storage: data stays on the owner's device, with no server to pay for or go down
- **vite-plugin-pwa** for an installable, offline-first app that works with no signal, which matters in the Philippines
- **Vitest** + **Testing Library**, with 108 tests over the sale, order, catalog, CSV and import logic

Each sale saves the unit cost at that moment, so changing a price later doesn't rewrite past profit.

It started as a single HTML file in vanilla JavaScript. I rebuilt it in React and TypeScript in August 2026; the original is kept in [`_archive-v6-index.html`](_archive-v6-index.html).

## Running it

```bash
npm install
npm run dev      # start the dev server
npm test         # run the tests
npm run build    # type-check and build for production
```
