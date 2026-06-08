# FerroCredit Exchange — REST API Reference
**v2.3.1** (internal build 2.3.9-dev, idk the versioning is a mess, ask Priya)

Last edited: sometime last week probably. Nadia updated the auth section in April but I haven't reviewed it yet — TODO before we go live.

---

## Base URL

```
https://api.ferrocredit.io/v2
```

Staging:
```
https://staging-api.ferrocredit.io/v2
```

There's also a `v1` base still running for Kovalenko's integration. Do NOT deprecate it until CR-2291 is resolved. Seriously. I got yelled at last time.

---

## Authentication

All requests require a bearer token in the `Authorization` header.

```
Authorization: Bearer <your_api_token>
```

Tokens are scoped. Mintors, telemetry writers, and marketplace traders each get different token types. Don't mix them up — the error messages are garbage and it'll cost you an hour of debugging (blocked since Feb 9th, ticket #JIRA-8827, nobody cares apparently).

### Getting a token

```
POST /auth/token
```

**Body:**
```json
{
  "client_id": "your_client_id",
  "client_secret": "your_client_secret",
  "grant_type": "client_credentials"
}
```

**Response:**
```json
{
  "access_token": "fc_tok_...",
  "token_type": "bearer",
  "expires_in": 3600,
  "scope": "mint:read telemetry:write"
}
```

Tokens expire after 1 hour. Refresh before expiry or you'll get a 401 and your whole pipeline will fail silently. (Yes silently. Yes I know. #441.)

---

## Credit Minting

### Mint a credit batch

```
POST /credits/mint
```

Triggers the minting process for a set of verified ton-mile records. This goes through the validator, the carbon calc engine, and then queues for registry submission. The whole thing is async — see polling below.

**Required scope:** `mint:write`

**Request body:**
```json
{
  "operator_id": "string",
  "rail_segment_id": "string",
  "reporting_period": {
    "start": "2025-Q3",
    "end": "2025-Q4"
  },
  "ton_miles": 1847293.5,
  "locomotive_class": "AC4400CW",
  "fuel_type": "diesel",
  "emission_factor_override": null
}
```

`emission_factor_override` — leave null unless you really know what you're doing. The default factors come from the EPA/AAR joint table (calibrated Q1 2024, see internal doc `/calc/emission_factors_v7.pdf`). If you override and the auditor asks, that's on you.

**Response `202 Accepted`:**
```json
{
  "job_id": "mint_job_abc123",
  "status": "queued",
  "estimated_processing_ms": 4200,
  "credits_estimated": null
}
```

Estimated processing time is a lie. It's usually 30-60 seconds under load. The 4200 number is hardcoded from a benchmark Tomasz ran in March on a Tuesday with no traffic. Don't trust it.

### Poll mint job status

```
GET /credits/mint/{job_id}
```

```json
{
  "job_id": "mint_job_abc123",
  "status": "complete",
  "credits_issued": 312,
  "credit_ids": ["fc_crd_000x1", "fc_crd_000x2"],
  "registry_txn": "0xdeadbeef...",
  "completed_at": "2025-11-04T03:12:44Z"
}
```

Possible statuses: `queued`, `processing`, `validating`, `complete`, `failed`, `rejected_by_registry`

`rejected_by_registry` is real and happens more than I'd like. Usually means the segment ID didn't match what the Class I reported. Talk to ops.

### List credits

```
GET /credits
```

Query params:
- `operator_id` — filter by operator
- `period` — e.g. `2025-Q4`
- `status` — `active`, `retired`, `listed`, `sold`
- `page`, `per_page` — pagination, default 50 per page max 200

---

## Telemetry Ingestion

This is the firehose. On-locomotive telemetry comes in here — fuel burn, GPS, consist data, everything. We parse it server-side and feed it into the emission calc pipeline.

> ⚠️ **Rate limit:** 500 req/min per operator. We raised this from 200 last month but haven't updated the SDK yet — TODO ask Fatima to update sdk-python before the Rio Grande pilot. She knows.

### Ingest telemetry event

```
POST /telemetry/ingest
```

**Required scope:** `telemetry:write`

**Body:**
```json
{
  "locomotive_id": "string",
  "operator_id": "string",
  "timestamp_utc": "2025-11-03T18:44:01Z",
  "latitude": 41.2565,
  "longitude": -95.9345,
  "speed_mph": 42.3,
  "fuel_burn_gal_hr": 18.7,
  "gross_tons_hauled": 7240,
  "consist_count": 3,
  "event_type": "en_route"
}
```

`event_type` values: `en_route`, `idle`, `dynamic_brake`, `helper_cut_in`, `helper_cut_out`, `stopped`

We don't do anything useful with `helper_cut_in` yet. It's stored but not factored into calc. TODO: CR-2301 has been open since forever.

**Response `200 OK`:**
```json
{
  "event_id": "tel_evt_xyz789",
  "received_at": "2025-11-03T18:44:01.342Z",
  "validation_warnings": []
}
```

Validation warnings are non-fatal. Common one you'll see: `"fuel_burn_outlier"` — this fires when instantaneous burn is more than 3σ from operator baseline. We don't reject, we flag. Auditors want to see these resolved before credit issuance. 3σ threshold was literally just guessed by me at 2am, there's no statistical backing, don't tell the auditors — TODO: get Dmitri to review this before SOC2 audit (blocked since March 14).

### Batch telemetry upload

```
POST /telemetry/batch
```

Upload a JSONL file or array of up to 10,000 events. Max payload 50MB. If you're going over that you need to talk to us about a dedicated ingestion pipeline (a few operators already have this, not documented here yet because the endpoint changes per-customer, не спрашивайте меня почему).

```json
{
  "events": [ ...array of event objects... ]
}
```

Or send raw JSONL with `Content-Type: application/x-ndjson`.

Returns:
```json
{
  "batch_id": "bat_001abc",
  "accepted": 9981,
  "rejected": 19,
  "rejection_reasons": [
    { "index": 44, "reason": "missing_locomotive_id" }
  ]
}
```

---

## Marketplace Trading

The exchange side. Credits that are `listed` can be traded here. Buyers don't need a mint scope, just `market:read` and `market:write`.

### List marketplace credits

```
GET /market/listings
```

Query params:
- `min_price_usd` / `max_price_usd`
- `operator_id` — if you want to buy from a specific railroad
- `vintage` — reporting period, e.g. `2025-Q3`
- `verified_only` — boolean, default `true`

**Response:**
```json
{
  "listings": [
    {
      "listing_id": "lst_abc001",
      "credit_id": "fc_crd_000x1",
      "operator": "San Joaquin Valley Railroad",
      "vintage": "2025-Q3",
      "price_usd": 24.50,
      "quantity": 1,
      "co2e_tonnes": 1.0,
      "registry_verified": true
    }
  ],
  "total": 1402,
  "page": 1
}
```

Price is per credit. One credit = one metric tonne CO2e. Prices are set by the seller; we take a 2.1% platform fee on settlement. (It was 1.8% until last month, if you have an old integration and the numbers don't add up — that's why.)

### Create a listing

```
POST /market/listings
```

**Required scope:** `market:write` + must own the credit

```json
{
  "credit_id": "fc_crd_000x1",
  "price_usd": 24.50,
  "expiry": "2026-03-31"
}
```

Listing expiry is optional. If omitted, listing stays open until cancelled or sold.

### Purchase a credit

```
POST /market/purchase
```

```json
{
  "listing_id": "lst_abc001",
  "buyer_entity_id": "ent_buyer123",
  "payment_method": "wire",
  "retirement_intent": false
}
```

`retirement_intent: true` means you want to immediately retire the credit for offset claims. Once retired it can't be resold. Make sure your buyer knows this — we've had two support tickets this month from people who didn't read the docs. Alors, lisez la documentation.

**Response `200 OK`:**
```json
{
  "transaction_id": "txn_00zz99",
  "status": "pending_settlement",
  "settlement_eta": "2025-11-05T00:00:00Z",
  "platform_fee_usd": 0.514,
  "total_charged_usd": 24.514
}
```

Settlement is T+2 for wire. Card (when we enable it, some day, CR-2188) would be instant. Don't ask when.

### Retire a credit

```
POST /credits/{credit_id}/retire
```

Marks the credit as permanently retired. Writes to the on-chain registry. Irreversible — and I mean it, I've had to explain this to ops three times now.

```json
{
  "retirement_reason": "voluntary_offset",
  "retiring_entity": "Acme Corp",
  "vintage_claim_year": 2025
}
```

---

## Errors

We try to follow RFC 7807 but honestly some older endpoints just return `{"error": "something went wrong"}`. Working on it.

| Code | Meaning |
|------|---------|
| 400  | Bad request — check your payload |
| 401  | Token expired or invalid scope |
| 403  | Not your resource |
| 404  | Doesn't exist (or isn't visible to your scope, same thing) |
| 409  | Conflict — credit already listed, already retired, etc |
| 422  | Validation failed — response body has field-level details |
| 429  | Rate limited |
| 500  | Our fault, sorry, pagerduty should have woken someone up |
| 503  | Registry is down, it happens, retry with backoff |

500s that are actually 422s in disguise: known problem with the mint validator, see #441. I'll fix it.

---

## SDKs

- Python: `pip install ferrocredit` — v0.9.2, maybe v0.9.3 by the time you read this
- Node: `npm install @ferrocredit/sdk` — v0.8.x, lags the Python one by a few weeks because I hate javascript
- Others: 요청하면 고려해볼게요

---

## Webhooks

Not documented yet. They exist. POST to `/webhooks/register` with a `url` and `events` array. Events are: `credit.minted`, `credit.listed`, `credit.sold`, `credit.retired`, `telemetry.batch_complete`. 

Signature validation uses HMAC-SHA256 with your webhook secret. Header is `X-FerroCredit-Signature`. I'll write this up properly soon, keep saying that.

---

*Questions: hit up #ferro-api in Slack or find me (you know who I am). Do not email support@, they will not understand your question.*