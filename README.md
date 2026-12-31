# Bilal Ramadan

Backend engineer in Cairo. I build the software small businesses in Egypt run on every day: point of sale for restaurants and cafés, distribution and accounting for wholesalers, and the ordering layer in between.

**NEXORA** is the company behind it. [Company website](https://nexora-company-portfolio.pages.dev) · [Personal portfolio](https://blalramdane.github.io)

## What I am building now

**[NEXORA ERP](https://github.com/blalramdane/nexora-erp-dl)** is the current focus: distribution and accounting for wholesalers, from purchase to settlement. Windows desktop that works offline, hosted when a team needs it. Arabic first, built around how the work actually happens in a warehouse and on a van.

Alongside it:
- **NEXORA POS**: restaurant and café point of sale, live in 11 venues. Offline with queued sync, idempotency keys, an append-only event log per order. The source of truth is the private `aljazeera-pos` repository; installers are published in [npos-dl](https://github.com/blalramdane/npos-dl).
- **NEXORA Distribution OS**: [the public reference build](https://github.com/blalramdane/nexora-distribution-os). Laravel 13 API with ledger-based stock and tenant isolation, Next.js PWA with an offline sync queue, feature tests over the money paths.
- **QR ordering**: per-table QR, the venue owns its menu from inside the POS, the cashier confirms before a kitchen ticket prints.

## Other work

- [AI DevOS](https://github.com/blalramdane/ai-devos): a local-first development environment in TypeScript. Project memory, agent task state, a tool gateway with safety boundaries, and verification results treated as part of completion.
- [NEXORA Growth OS](https://github.com/blalramdane/nexora-growth-os): client acquisition and content operations.
- Yaqeen Company: Arabic marketing site for a concrete drilling and cutting contractor. Seven pages, RTL, plain HTML, CSS and JavaScript.
- Signature 9 Real Estate: listings, owners and follow-ups for an agency, offline-capable, built for phones.

## What I work with

Laravel and PHP, MySQL and PostgreSQL, React and TypeScript, Next.js, Node and Express, C# and .NET, Python for tooling. Git and GitHub Actions, deployed on Linux hosts.

## How I work

Every change ships with tests and a way back. Anything untested gets said out loud instead of assumed.

Open to backend, implementation and support roles in Egypt, and to businesses that need any of the above built or maintained.
