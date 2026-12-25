# PDP (Product Detail Page) — backend requirements

Query contract and read path that power the storefront PDP.
Draft. Not yet Gate A approved. Service owner: Catalog.

Cross-references: [frontend/pdp.md](../frontend/pdp.md) owns presentation
and interaction. The data model is the canonical product format
([product-schema/](../product-schema/README.md)): `ProductGroup` with
`hasVariant` products, per-variant `Offer`, variant-level attribute
overrides. Viewer-context and access-control semantics are the same as
[backend/plp.md](plp.md) BR-2, BR-3 and BR-19, with this contract's
addition: anonymous contexts receive list prices (BR-2, BR-8). The
storefront sells B2B: the PDP contract carries availability only, no
delivery estimates, lead times or dispatch cutoffs; a binding delivery
promise belongs to the order lifecycle (SalesOrder/Notification scope),
after any negotiation, pricing and manual handling.

## Query contract (Catalog schema.json)

- BR-1: The Catalog service publishes a PDP query in its `schema.json`:
  input = product group ref or variant ref, viewer context; output =
  the full canonical product document (group fields, all variants with
  `variesBy` axis values, SKU, per-variant Offer, availability and
  `additionalProperty` overrides) and pack-size/MOQ display values per
  variant. The Offer price is the list price (public); no other price
  is stored on the product.
- BR-2: Reachable only through the gateway with signed requests
  (X-Signature HMAC, conventions.md); no public unsigned route. Same
  viewer-context scoping as the PLP: merchant-account context, one
  currency per response. Anonymous contexts receive list prices only,
  never per-account data; authenticated merchant contexts additionally
  receive the account's discount percentage and net price (BR-8).
- BR-3: A variant-ref query returns the same group document with that
  variant marked as the selected facing; the group is always returned
  whole, never an isolated variant payload.
- BR-4: The PDP query is served from the catalog primary database. The
  search service is not on the PDP read path: a search outage cannot
  break the PDP (backend/plp.md BR-15 degrades the PLP only).
- BR-5: The response is the canonical format document as published, so
  frontend structured-data generation (frontend FR-19) needs no
  server-side transformation. Availability and price are always
  per-variant (canonical schema: per-variant Offer only); no
  group-level offer is ever synthesized.

## Commerce display data

- BR-6: The PDP contract carries availability only: per-variant status
  from the Offer (schema.org availability values, per the canonical
  format). It does not model delivery estimates, lead times or dispatch
  cutoffs. B2B orders can involve negotiated pricing, freight terms
  and manual handling (SalesOrderRequiresManualAction), so no delivery
  promise is computable at product scope.
- BR-7: Pack size and MOQ display values per variant SKU arrive as a
  business event published by Checkout (source of truth: Checkout owns
  cart validation of MOQ and pack sizes, Architecture.md), projected
  into a local Catalog read model: transactional outbox on the
  publisher, processed_events idempotency on the consumer, no HTTP
  dependency between the services, Catalog never reads Checkout. The
  event name and payload shape are defined at Gate A; this adds a
  published event to Checkout's contract, and Architecture.md's
  service table must reflect it at Gate A.
- BR-8: Per-account discount: the list price is the public per-variant
  Offer price in the canonical format. The per-account discount
  percentage is owned by the Merchant service (Architecture.md:
  merchant discounts) and arrives as a business event projected into a
  local Catalog read model, same pattern as BR-7 (outbox,
  processed_events, no HTTP dependency). For authenticated merchant
  contexts the PDP query returns, per variant: list price, the
  account's discount percentage, and the net price (list minus the
  account discount), with the net price always derived, never stored
  on the product. Anonymous contexts receive list prices only; no
  per-account price or discount ever leaves an authenticated,
  merchant-scoped response. This adds a published event to Merchant's
  contract; Architecture.md's service table must reflect it at Gate A.
- BR-9: The contract cannot express urgency the data does not
  support: stock statuses and any scarcity messaging derive only from
  real offer and state data. Fabricated low-stock counters are
  unrepresentable, not merely discouraged.

## Consistency and updates

- BR-10: PDP data reflects the catalog primary store, kept current
  through `ProductUpdated` via the transactional outbox. Redelivered
  events are no-ops (processed_events); updates are idempotent.
  Freshness is next-request: a PDP query always reflects the last
  processed event, no configured staleness window. B2B buyers refresh
  quoted data at repurchase intervals; sub-second consistency would be
  consumer-retail thinking.
- BR-11: Anonymous PDP responses contain list prices only (public
  data) and may be cached and statically rendered; authenticated
  merchant responses are per-request and never served cross-merchant
  from cache (same rule as backend/plp.md BR-18). A cached anonymous
  response never contains a discount or net price.

## Non-functional

- BR-12: PDP query p95 under 200 ms at normal load. At 5x load the PDP
  degrades by larger latency, never by wrong results.

## Out of scope

- Cart validation, VAT computation and binding order-time delivery
  promises (Checkout service, separate feature files).
- Delivery estimates, lead-time modeling, order-cutoff and
  same-day-dispatch semantics (consumer-retail patterns; the B2B
  contract carries availability only, BR-6).
- Reviews, ratings and Q&A data (no source in the platform).
- Recommendations and merchandising (no engine yet).

## Open questions

None. (The delivery-estimate ownership and lead-time questions were
resolved by dropping estimates from the PDP scope, BR-6; reopen at
Gate A if procurement feedback asks for restock dates.)
