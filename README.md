# bidscout

Search several auction sites at once from n8n: real total cost, fair-price
estimate, daily digest.

Status: design done, no workflows yet.

## How it works

- **Core**: runs on a schedule, calls the adapters, stores lots, computes
  costs, writes the digest. It knows nothing about any specific site.
- **Site adapters**: one sub-workflow per auction site.
- **Channel adapters**: optional, deliver the digest (email, Telegram, ...).
- **Price source adapters**: reference prices for the fair estimate.

Contracts: [docs/adapter-contract.md](docs/adapter-contract.md).
Tables: [schema/tables.json](schema/tables.json).

Total cost = bid + buyer fee (percentage and fixed) + VAT + shipping.

## Requirements

- n8n with data tables (built on 2.43.7, Community Edition).

## Install

1. Clone this repo.
2. Import every file under `workflows/` into n8n.
3. Run the `setup` workflow once to create the data tables.
4. Copy `config.example.json` to `config.json` and edit your searches.
5. Add your own credentials in n8n. They are never stored here.

## Update

`git pull`, then re-import the changed workflow files.

## Repo layout

```
workflows/core/           core, auction-end alert, archive page
workflows/adapters/       one file per auction site
workflows/channels/       one file per notification channel
workflows/price-sources/  one file per price source
schema/                   data table definitions
docs/                     adapter contracts
```

## Adapter roadmap

1. Catawiki (prototype)
2. GSD Auctions
3. XLauctions
4. Troostwijk

## Notes

- Sites offer no official public API: adapters read page data and can break
  when a site changes. Check each site's terms of use and keep polling low.
- `config.json`, credentials and table contents stay local.
