# PDP (Product Detail Page) — frontend requirements

Storefront product detail page for one product group and its variants.
Draft. Sources: Baymard checkout UX research (cost-transparency finding,
applied at the PDP; the delivery-date and cutoff-countdown findings are
consumer-retail-specific and intentionally not adopted: B2B orders can
involve negotiated pricing, freight terms and manual handling, so the
PDP makes no delivery promise); canonical product format
([product-schema/](../product-schema/README.md)). Not yet Gate A
approved.

Cross-references: [backend/pdp.md](../backend/pdp.md) owns the PDP
query contract, viewer scoping and availability data. This file owns
presentation and interaction only. The list-to-PDP flow (state restore
on back navigation) is owned by [frontend/plp.md](plp.md) FR-15 and is
not restated here.

Scope: the storefront PDP for one product group. Cart, checkout and
account flows are separate feature files; the PDP only hands over to
them. The storefront sells B2B: list prices are public, net prices and
MOQ are per-account, so ordering is an authenticated-session
capability, and a binding delivery promise belongs to the order
lifecycle (after order placement), never to the PDP.

## URL and variants

- FR-1: One PDP per product group at one canonical group URL. The
  selected variant is carried in a query parameter (`?variant=<sku>`),
  so a fully selected variant is shareable and reopens identically,
  while the anonymous static page stays one HTML document per group
  (FR-18).
- FR-2: Variant axes (`variesBy`) each render one selector (same
  pattern as PLP FR-6). Selecting values for every axis resolves one
  variant and updates the page in place: image gallery, SKU, price,
  availability, pack-size/MOQ. No page reload.
- FR-3: Axis combinations with no existing variant, and variants that
  are OutOfStock, stay visible but render as unavailable (dimmed, not
  selectable), never hidden; a selection never dead-ends.

## Gallery

- FR-4: All images of the selected variant render as thumbnails (the
  group image set until a variant with its own image is selected). No
  imageless state at any time.
- FR-5: Images show actual contents; multipacks and kits show all
  included items (same rule as PLP FR-5; misleading pack imagery is a
  defect).
- FR-6: The main image zooms (hover or click); thumbnails and zoom are
  keyboard operable.

## Prices

- FR-7: The price shown is the selected variant's Offer price (the
  list price, canonical schema: per-variant Offer only) with its ISO
  4217 currency. Before a full selection, the page shows a "from"
  price: the facing variant's list price per the backend rule
  (backend/plp.md BR-11), labeled as "from".
- FR-8: Anonymous visitors see list prices. Authenticated merchant
  sessions see the list price, the account's discount percentage and
  the resulting net price (list minus the account discount, backend
  BR-8), rendered together so the saving is verifiable. Per-account
  net prices never render for anonymous visitors (Architecture.md).
  PLP alignment: anonymous list-price presentation must match the PLP
  decision (frontend/plp.md Open question 1).
- FR-9: The VAT treatment of every shown price (list and net) is stated
  next to it (net plus VAT rate note, or gross, per the viewer's price
  context), so the cost breakdown is never first revealed at checkout.
  Baymard: extra costs are the top abandonment driver, so cost
  transparency belongs before the buy decision, not at payment.
- FR-10: The buy box links the total-cost picture early: price with VAT
  treatment and a shipping-cost basis or freight-terms entry point
  render above the fold, not only at checkout.

## Availability

- FR-11: The PDP shows the selected variant's availability status from
  its Offer (in stock / out of stock / preorder, canonical schema.org
  availability values), updated in place on variant switch. Nothing
  stronger: no delivery date ranges, no speed labels, no countdowns.
  B2B orders can involve negotiation and manual handling
  (SalesOrderRequiresManualAction exists in the platform), so any
  delivery promise belongs to the order confirmation, not the PDP.

## Buy box

- FR-12: The quantity input steps in the selected variant's pack size
  and enforces its MOQ before add-to-cart. The constraint (pack size,
  MOQ) is visible next to the quantity input, sourced from backend
  BR-7; it is never discovered as a cart error afterwards.
- FR-13: Add-to-cart keeps the visitor on the PDP: inline confirmation
  and an updated cart indicator (item count, line total), never a
  navigational redirect to the cart page.
- FR-14: An out-of-stock selected variant renders an honest unbuyable
  state: no add-to-cart, no fabricated urgency. Low-stock messaging
  renders only from real data (backend BR-9); scarcity without data
  behind it is a defect.
- FR-15: The buy box (quantity, add-to-cart) renders only for an
  authenticated merchant session. Anonymous visitors see an
  authenticate CTA in its place; anonymous add-to-cart is not a
  feature. Net prices and MOQ are per-account, so an anonymous order
  line would carry no meaningful data.

## EU B2C disclosures (full display is PDP scope)

- FR-16: The PDP displays the full disclosure set from the canonical
  format: material composition full text matching the physical label
  wording, the statutory 2-year guarantee plus any commercial
  guarantee with its scope and duration, and the Digital Product
  Passport link with its identifier. Shapes and semantics in
  [product-schema/](../product-schema/README.md); linked, not restated.
- FR-17: Variant-level overrides (`additionalProperty`) replace the
  group value wherever displayed; an override is surfaced, never hidden
  behind the group value.

## Crawlability and performance

- FR-18: Anonymous PDPs (list prices only) are static-first,
  server-rendered; merchant sessions with per-account net prices
  render per request, per Architecture.md. Per-account net prices
  never appear in statically cached HTML.
- FR-19: The PDP embeds schema.org structured data generated from the
  canonical format: the group as one product with per-variant offers and
  `variesBy`, consistent with the variant-aware feed requirement in
  [product-schema/README.md](../product-schema/README.md) and PLP FR-24.
- FR-20: A failed PDP query shows a retry affordance and the last
  rendered state, not a blank error page; a degraded (stale-label)
  response renders labeled as degraded.

## Accessibility

- FR-21: Variant selectors, gallery, quantity and add-to-cart are
  keyboard operable. On variant switch, the changed price/availability
  region is announced (focus or ARIA live), so the update is
  perceivable without sight.

## Out of scope

- Cart, checkout and their cost revalidation (separate feature files).
- Anonymous add-to-cart and price-less cart lines (dropped: ordering is
  a per-account capability, FR-15).
- Product reviews, ratings, Q&A (no data source in the platform yet).
- Recommendations, recently viewed, cross-sell bundles.
- Wishlist and price alerts.
- Delivery estimates, lead-time display, order-cutoff countdowns and
  same-day-dispatch urgency patterns (consumer-retail patterns; a
  binding delivery promise belongs to the order lifecycle, after any
  negotiation, pricing and manual handling).

## Open questions

None. (Availability-only presentation resolved the delivery-estimate
and lead-time questions; reopen at Gate A if procurement feedback asks
for restock dates.)
