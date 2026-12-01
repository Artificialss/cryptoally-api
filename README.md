<div align="center">
  <img src=".github/logo.svg" alt="CryptoAlly logo" width="120" />

  # CryptoAlly API
</div>

<p align="center">
  <a href="https://github.com/Artificialss/cryptoally-api/releases"><img alt="Release" src="https://img.shields.io/badge/release-v1.3.0-blueviolet.svg"></a>
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/badge/license-MIT-blue.svg"></a>
  <img alt="Rust" src="https://img.shields.io/badge/rust-2021-orange.svg">
  <img alt="Status" src="https://img.shields.io/badge/status-live-brightgreen.svg">
  <a href="https://www.cryptoally.dev"><img alt="API status" src="https://img.shields.io/badge/api-www.cryptoally.dev-informational.svg"></a>
</p>

Historical price and catalog data for **2,344 assets** — crypto, stablecoins, US
stocks/ETFs, commodities, and 39 international stock markets — served as a REST/JSON
API. Built in Rust, deployed on [Vercel's official Rust runtime](https://vercel.com/docs/functions/runtimes/rust).

The API and the data it serves are a **commercial, proprietary service** — not a free
service and not open data. Access requires an API key issued to a customer.

This repository is the **engineering reference** for the API: its real source
(architecture, routing, auth, database access), with the source code MIT-licensed. It does
not contain the database schema, the data-ingestion pipeline, or any proprietary data —
every example below is a real, live response, but this repo itself ships no data. For
plans, current docs, and to request an API key, see
**[www.cryptoally.dev](https://www.cryptoally.dev)**.

## Table of contents

- [Quick start](#quick-start)
- [Authentication](#authentication)
- [Endpoints](#endpoints)
  - [`GET /api/health`](#get-apihealth)
  - [`GET /api/assets`](#get-apiassets)
  - [`GET /api/markets`](#get-apimarkets)
  - [`GET /api/prices`](#get-apiprices)
  - [`GET /api/catalog`](#get-apicatalog)
  - [`GET /api/fx`](#get-apifx)
  - [`GET /api/fx/currencies`](#get-apifxcurrencies)
- [Markets covered](#markets-covered)
- [Architecture](#architecture)
- [Usage & access](#usage--access)
- [License](#license)
- [About](#about)

## Quick start

```bash
curl -H "x-api-key: YOUR_KEY" \
  "https://www.cryptoally.dev/api/prices?market=crypto&symbol=bitcoin&from=2024-01-01&to=2024-01-03"
```

```json
[
  {
    "date": "2024-01-02",
    "open": null,
    "high": null,
    "low": null,
    "close": "0.2044446262",
    "origin": "bcb-ptax"
  },
  {
    "date": "2024-01-03",
    "open": null,
    "high": null,
    "low": null,
    "close": "0.2032148591",
    "origin": "bcb-ptax"
  }
]
```

Every value is USD per 1 unit of `currency` (e.g. a `close` of `0.2044446262` for BRL
means 1 BRL was worth about $0.204 USD that day) — normalized to this direction
server-side regardless of which way the underlying source quotes it, so every
currency's data means the same thing. Only days the source publishes a rate are
returned (no weekends or bank holidays); use the most recent earlier date to fill gaps.

To convert between two non-USD currencies, divide their rates for the same date
(e.g. EUR per BRL = BRL `close` / EUR `close`).

### `GET /api/fx/currencies`

Every currency `/api/fx` accepts, with its newest rate. Useful for building a currency
picker. No parameters.

```bash
curl -H "x-api-key: YOUR_KEY" "https://www.cryptoally.dev/api/fx/currencies"
```

```json
[
  {
    "code": "AED",
    "name": "UAE Dirham",
    "latest_date": "2026-11-29",
    "latest_close": "0.2722866611",
    "origin": "yahoo"
  },
  {
    "code": "BRL",
    "name": "Brazilian Real",
    "latest_date": "2026-11-30",
    "latest_close": "0.1801866734",
    "origin": "bcb-ptax"
  }
]
```

Sorted by `code`. `latest_*` and `origin` are `null` for a currency with no rates loaded
yet.

## Markets covered

2,344 assets across 42 markets — 39 international stock exchanges, US equities/ETFs,
crypto, and commodities (prices through 2026-11-27; crypto and weekend-trading Gulf markets through 2026-11-29):

| Market | Assets |
|---|---:|
| Japan | 225 |
| India | 200 |
| South Korea | 200 |
| Australia | 196 |
| United States | 182 |
| Turkey | 100 |
| United Kingdom | 100 |
| Brazil | 90 |
| Crypto | 62 |
| United Arab Emirates | 61 |
| Canada | 60 |
| Saudi Arabia | 60 |
| China | 50 |
| China STAR 50 | 50 |
| Colombia | 50 |
| Kuwait | 50 |
| Qatar | 50 |
| Russia | 50 |
| Taiwan | 50 |
| New Zealand | 48 |
| Peru | 43 |
| South Africa | 33 |
| Mexico | 32 |
| Chile | 31 |
| Singapore | 30 |
| Vietnam | 30 |
| Egypt | 27 |
| Austria | 20 |
| Hungary | 20 |
| Poland | 20 |
| Switzerland | 20 |
| Argentina | 19 |
| Germany | 17 |
| Portugal | 17 |
| France | 15 |
| Czech Republic | 14 |
| Netherlands | 6 |
| Italy | 5 |
| Commodities | 4 |
| Spain | 4 |
| Belgium | 2 |
| Finland | 1 |
| **Total** | **2,344** |

Query any of these via `/api/assets?market=<slug>` — slugs are lowercase, e.g. `japan`,
`south_korea`, `uae`, `crypto`, `china_star50`. List them all, with counts and the latest
price date, via [`GET /api/markets`](#get-apimarkets).

## Architecture

- **Clean architecture, dependency-inversion layers**:
  - `domain/` — entities, newtypes (`AssetId`, `MarketSlug`, `Lang`, `ApiKeyHash`, …),
    and repository traits ("ports"). No `sqlx`, no `axum` — this layer knows nothing
    about HTTP or Postgres.
  - `application/` — thin services orchestrating the ports.
  - `infrastructure/` — the real Postgres-backed repository implementations.
  - `http/` — the axum `Router`, handlers, auth middleware, error mapping.
- **One axum `Router`, one Vercel function.** Every route is matched for real inside
  axum (not per-file bins) — this is what makes auth a single middleware `Layer`
  instead of copy-pasted per handler, and what makes the endpoints properly testable.
- **SQL injection is structurally ruled out, not just avoided.** Every query goes
  through `sqlx` with parameterized, compile-time-checked binds — no query is ever
  built by string interpolation.
- **Newtype pattern.** `AssetId(i64)`, `MarketSlug(String)`, `ApiKeyPlaintext` vs.
  `ApiKeyHash` — wrapping primitives so the type system, not convention, prevents
  mixing up e.g. a plaintext key and a stored hash.
- **Least-privilege database access.** The API's runtime credential is read-only and
  distinct from any credential used by data ingestion, which runs entirely
  out-of-band from this API. There is no write endpoint, authenticated or otherwise.
- **API-key auth**, SHA-256 hash lookup against a hashed-credential store — never
  plaintext at rest, never a JWT (no signed/stateless token here — a request is
  checked against the database on every call, which is what makes a key instantly
  revocable).
- **Tested against fakes, not a live database.** `domain::ports` traits mean the HTTP
  layer — routing, auth, status codes, JSON shape — is exercised end-to-end in tests
  through in-memory fake repositories, with zero database dependency in the test
  process.

## Usage & access

The CryptoAlly API and its data are a **commercial service**. They are not free, not open
data, and not open for public use. Every endpoint except `/api/health` requires an API key
issued to a customer, and keys are currently issued on request rather than self-service.

**Terms of use**
- A key belongs to the account it was issued to. Do not share it, and do not embed it in
  public code or in an app or page that anyone can read.
- Usage limits are set per plan and apply per key.
- No redistribution, resale, bulk copying, scraping, or building a competing dataset from
  the responses.
- Abuse leads to suspension or revocation of the key.
- If you display, publish, or build on data from this API, credit
  **[Artificialss](https://artificialss.ai)**:

```
Data provided by Artificialss (https://artificialss.ai)
```

Prefer a badge? Use this markdown:

```
[![Powered by Artificialss](https://img.shields.io/badge/powered%20by-Artificialss-blueviolet.svg)](https://artificialss.ai)
```

[![Powered by Artificialss](https://img.shields.io/badge/powered%20by-Artificialss-blueviolet.svg)](https://artificialss.ai)

Plans, pricing and the full, current terms live at
**[www.cryptoally.dev](https://www.cryptoally.dev/#usage)**; that page is the source of
truth, not this repository. To request a key, visit **[cryptoally.io](https://www.cryptoally.io)**.

## What's intentionally not here

This repo does not include: database schema or migrations, the data-ingestion
pipeline, any raw or processed dataset, deployment credentials/environment
configuration, or the API's homepage/UI. Those live in a separate, private repository.

## License

The source code in this repository is released under the [MIT License](LICENSE). This
covers the code only. The data, the API service, and the CryptoAlly and Artificialss names
are proprietary and all rights are reserved; see [Usage & access](#usage--access) above.

## About

CryptoAlly is built by **[Artificialss](https://artificialss.ai)**. This repository is
the public engineering reference for the API; the product itself — screeners, charts,
and the rest of the CryptoAlly experience — lives at
**[cryptoally.io](https://www.cryptoally.io)**, with the live API and its full docs at
**[www.cryptoally.dev](https://www.cryptoally.dev)**.

Under the hood: a Postgres database (hosted on [Neon](https://neon.tech), Vercel's
Marketplace-native serverless Postgres) holds every asset, market, and daily price
point, reachable only through this Rust API — no client, browser, or mobile app ever
connects to the database directly. The API itself runs on Vercel's official Rust
runtime, built around the clean-architecture layers documented above (`domain` /
`application` / `infrastructure` / `http`), with role-scoped database credentials
(`api_readonly` for every live request, a separate `seed_writer` for the offline
ingestion job) so the request path that serves you has no write access to the data at
all.

Questions, feedback, or an API key request? Reach out via
**[artificialss.ai](https://artificialss.ai)**.

---

<p align="center">Built by <a href="https://artificialss.ai">Artificialss</a></p>
