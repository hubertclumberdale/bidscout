# Adapter contracts

The core never knows which site, channel or price source it is talking to.
Each adapter is an n8n sub-workflow that honours one of the contracts below.

## Site adapter

Input:

| Field | Type | Notes |
|---|---|---|
| `keywords` | string | Search text |
| `type` | string | `exact` or `category` |
| `max_price` | number | Optional ceiling on the current bid |
| `country` | string | Buyer country, for shipping |

Output: one item per lot.

| Field | Type | Notes |
|---|---|---|
| `id` | string | `<adapter>:<site lot id>`, stable across runs |
| `title` | string | |
| `url` | string | |
| `current_price` | number | Current bid, fees excluded |
| `ends_at` | date | ISO 8601, UTC |
| `fee_pct` | number | Buyer fee, read per lot, never hard-coded per site |
| `fee_fixed` | number | Fixed buyer fee, 0 if none |
| `vat_pct` | number | VAT still to add on top; 0 if already included |
| `ships` | boolean | `false` = pickup only (the lot is kept and labelled) |
| `shipping_cost` | number | To the buyer country; null if unknown |

The core computes `total_cost` and `fair_estimate`. Adapters must not.

An adapter that fails must throw. The core catches it, skips that site
and reports it in the digest.

## Channel adapter

Input: `{ "title": string, "body_markdown": string, "lots": Lot[] }`.
Delivers it and returns nothing. Channels are optional.

## Price source adapter

Input: `{ "brand": string, "model": string, "condition": "new" | "refurbished" }`.
Output: `{ "price": number | null, "source_url": string | null }`.
Returns `null` when no reliable match exists. Never a guess.
