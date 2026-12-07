# Bilal Ramadan

Backend developer in Cairo, Egypt. I build the software small businesses actually run on: point-of-sale, QR ordering, inventory and accounting systems.

## What I have shipped

**NEXORA POS**: a restaurant and cafe point-of-sale, running in 11 venues in Egypt. Laravel API with a React + TypeScript PWA. Built for unreliable connections: offline operation with a queued sync, idempotency keys, optimistic locking, an append-only event log per order, and a separate demo database for training.

**QR ordering**: a menu and ordering system where the venue controls its own menu from inside the POS and the hosted site only takes orders. Cashier confirmation before the kitchen, printed kitchen tickets, per-table QR codes. Live with paying venues.

**NEXORA ERP**: field distribution and accounting. Supplier to warehouse to vehicle to trip to customer to sale to collection to return to settlement. Ledger-based stock, tenant isolation, offline-first field app, Arabic RTL UI. Laravel, MySQL, C#, Android.

**Real-estate OS**: an Arabic listing, owner and follow-up system for an agency, built offline-first for staff working from phones.

## What I work with

Laravel and PHP, MySQL and PostgreSQL, React and TypeScript, Node and Express, C# and .NET, Python for tooling. Git, GitHub Actions, and Linux hosts (Railway, Render, Vercel) for deployment.

## How I work

Each change ships with tests and a rollback path, and anything untested gets said out loud. I write the tests before I trust a money path.

Currently building NEXORA ERP, and open to implementation, support and backend roles.
