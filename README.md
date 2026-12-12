# toad-research

Internal tool for a single Mercado Libre Uruguay (MLU) seller: market research before buying stock, then management of the seller's own store.

Project page (also the OAuth redirect URI): https://vola-trebla.github.io/toad-research/

## What it does
- **Market research (read-only):** MLU categories, catalog products and the offers competing on each product (number of sellers, prices), best sellers and search trends per category, and a landed-cost / margin calculator (purchase price, freight, duties, IVA, Mercado Libre selling fees, shipping cost).
- **Own store management:** listings, price and stock updates, buyer questions and messages, orders, shipments, claims, billing, promotions.

## How it works
- Runs locally on the seller's machine (Node.js + TypeScript). Not a public service, single user.
- OAuth 2.0 Authorization Code with PKCE; refresh token (`offline_access`) stored locally, never committed.
- Official Mercado Libre API only, no scraping. Respects rate limits with backoff on 429.

## Status
In development. Stage 1: market research. Stage 2: store management.
