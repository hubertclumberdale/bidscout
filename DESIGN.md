# bidscout — design

Status on 2026-12-01: design agreed, repo skeleton committed, no workflows built yet.

## 1. Goal

One place to search several auction sites, instead of checking each one by hand.
For every lot it shows what it really costs and whether it is a good deal, and
it sends one digest a day.

It must run unchanged on someone else's n8n (first user after Umberto: Daniel,
on his own homelab).

## 2. Needs

| Need | Detail |
|---|---|
| Sites | Dutch auction sites, mainly the ones that allow buying and shipping online |
| What is bought | Electronics (computers, mostly workstations) and antique furniture |
| Search style | Both exact items ("this model") and broad categories |
| Output | Daily digest |
| Real total cost | Bid + buyer fee + VAT + shipping |
| Fair estimate | Is the total cost a good price? |
| Auction-end alert | Only for lots marked as followed |
| Archive | A page with past searches, lots and price history |
| Portability | Same workflows for every user, only the config differs |
| Versioning | Everything in git |

## 3. Decisions

| Topic | Decision | Why |
|---|---|---|
| Engine | n8n | Already in use, self-hosted |
| Structure | Blind core + adapters | Swap or add a site without touching the core |
| Adapter types | Site, channel, price source | The same pattern for input, output and reference prices |
| Storage | n8n data tables | Stays inside n8n, nothing extra to host |
| Pickup-only lots | Kept, with a label | Still interesting, just flagged |
| Notifications | Optional channel adapters, none chosen yet | Each user picks their own; the digest is always stored anyway |
| Auction-end alert | Followed lots only | Avoids noise |
| "Follow" action | Link in the digest or click in the archive page | One webhook serves both |
| Archive page | Served by an n8n webhook | Ships with the workflows, no extra hosting |
| Fair estimate | Compare with the price of the item new | Simple reference |
| Estimate fallback | Refurbished price when the model is no longer sold new | Common for workstations |
| Antique furniture | "Not estimable" until own history is large enough | No "new" price exists |
| Repo | Private GitHub repo, `hubertclumberdale/bidscout` | Source of truth |
| Workflow editing | Files only, imported into n8n | No export automation needed for now |
| Language | English for repo, fields and docs | Matches the repo name |
| Adapter order | Catawiki, GSD Auctions, XLauctions, Troostwijk | Easiest and most useful first |
| Auctionmaster | Excluded for now | Site not identified |

## 4. Architecture

The core knows nothing about any site, channel or price source. It reads
tables and calls sub-workflows that honour a fixed contract
(see [adapter-contract.md](adapter-contract.md)).

```mermaid
flowchart LR
  subgraph Sites[Site adapters]
    A1[Catawiki]
    A2[GSD Auctions]
    A3[XLauctions]
    A4[Troostwijk]
  end
  subgraph Prices[Price source adapters]
    P1[New price]
    P2[Refurbished price]
  end
  CFG[User config] --> CORE[Core]
  A1 --> CORE
  A2 --> CORE
  A3 --> CORE
  A4 --> CORE
  P1 --> CORE
  P2 --> CORE
  CORE --> D[Digest table, always on]
  CORE --> C1[Channel adapter, optional]
  CORE --> ARCH[Archive page]
```

What differs between two users is the config only: searches, country, active
adapters, active channels.

## 5. Core flow

```mermaid
flowchart TD
  T[Schedule trigger] --> R[Read active searches and adapters]
  R --> C[Call each site adapter for each search]
  C --> S[Save lots: insert new, update price, append price history]
  S --> E[Enrich new lots: total cost, fair estimate, labels]
  E --> G[Write daily digest to table]
  G --> N[Send to active channels, if any]
```

- A failing adapter does not stop the run. It is skipped and reported in the digest.
- Only new lots are enriched, to keep the AI and price lookups cheap.

A second, smaller workflow runs more often and handles the auction-end alert.

## 6. Follow and archive

```mermaid
flowchart LR
  DG[Digest: follow link per lot] --> W[n8n webhook: mark lot followed]
  AP[Archive page: searches, lots, history] --> W
  W --> AL[Auction-end alert, followed lots only]
```

## 7. Total cost

`total_cost = bid + bid x fee_pct + fee_fixed + VAT + shipping_cost`

- `fee_pct` is read per lot, never hard-coded per site (some sites vary it).
- `fee_fixed` covers flat fees such as Catawiki's.
- `vat_pct` is 0 when VAT is already included in the fee or price.

## 8. Fair estimate

```mermaid
flowchart LR
  L[Lot title] --> AI[Local AI: extract brand and model]
  AI --> PS[Price source adapter]
  PS --> CMP[Compare with total cost: real discount %]
```

| Case | Reference |
|---|---|
| Electronics, model still sold | Price new |
| Workstation no longer sold new | Refurbished price of the same model |
| Antique furniture | None at first; later, own history of closed auctions |
| Generic or mixed lot | "Not estimable" |

Rule: no reliable match means no number. Never a guess.

## 9. Data tables

```mermaid
erDiagram
  SEARCHES ||--o{ LOTS : finds
  ADAPTERS ||--o{ LOTS : provides
  LOTS ||--o{ PRICE_HISTORY : records
  SEARCHES {
    string id PK
    string keywords
    string type
    number max_price
    boolean active
  }
  ADAPTERS {
    string id PK
    string name
    string workflow_id
    boolean active
    date last_ok
  }
  CHANNELS {
    string id PK
    string name
    string workflow_id
    boolean active
  }
  LOTS {
    string id PK
    string adapter_id FK
    string search_id FK
    string title
    string url
    number current_price
    date ends_at
    number fee_pct
    number fee_fixed
    number vat_pct
    boolean ships
    number shipping_cost
    number total_cost
    number fair_estimate
    boolean followed
  }
  PRICE_HISTORY {
    string lot_id FK
    number price
    date seen_at
  }
  DIGESTS {
    date date
    string content
  }
```

- Site adapters fill `title` to `shipping_cost`.
- The core fills `total_cost` and `fair_estimate`.
- `ships = false` becomes the "pickup only" label.

Machine-readable version: [../schema/tables.json](../schema/tables.json).

## 10. Versioning

n8n Community Edition has no built-in git integration, so the repo is the
source of truth and workflows travel as JSON files.

| In the repo | Stays local |
|---|---|
| Workflow JSON files | Credentials |
| Table schema and `setup` workflow | Table contents (lots, history) |
| `config.example.json` | Personal `config.json` |
| Docs | |

- Install: clone, import the files under `workflows/`, run `setup`, add config and credentials.
- Update: `git pull`, re-import the changed files.
- Built on n8n 2.43.7.

## 11. Sites: first findings

From web research on 2026-12-01. Not yet checked on the sites themselves.

| Site | Buyer fee | Shipping | Notes |
|---|---|---|---|
| Catawiki | 9% + EUR 3, VAT included | Set per lot by the seller, per country | Cleanest costs; best fit for antique furniture |
| GSD Auctions | 17% | Parcel from EUR 8.95, pallet from EUR 65 | Figures from their Marktplaats ads, to confirm |
| XLauctions | Not found | Per lot: shipped or pickup only | |
| Troostwijk | Varies by country and possibly by lot | No own transport; buyer arranges a carrier | Mostly "pickup only" in practice |
| BVA | Unknown | Unknown | Check whether it is still separate from Troostwijk |

No official public API was found for any of them. Third-party scrapers for
Catawiki and Troostwijk read JSON embedded in the pages, which suggests a
plain HTTP request from n8n is enough, without a browser.

## 12. Risks

| Risk | Mitigation |
|---|---|
| A site changes its pages and the adapter breaks | Contract isolates the failure; digest reports it |
| Automated access may be against a site's terms of use | Read the terms before enabling an adapter; keep polling low |
| AI misreads brand or model | No match means "not estimable" |
| Workflow IDs differ between n8n instances | To be handled in the `setup` workflow |

## 13. Open points

- Notification channel (email, Telegram, Home Assistant, ...).
- Which price sources to use for new and refurbished prices.
- Polling frequency.
- Confirm fees and shipping on each site.
- Confirm how the data table node works on n8n 2.43.7.

## 14. Next steps

1. `setup` workflow that creates the data tables.
2. Catawiki site adapter (prototype).
3. Core workflow with digest stored in the table.
4. Archive page and follow webhook.
5. Fair estimate with a first price source.
6. GSD Auctions, XLauctions, Troostwijk adapters.
7. First notification channel.
