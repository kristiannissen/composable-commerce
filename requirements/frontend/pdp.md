# PDP (Product Detail Page) — frontend requirements

Storefront product detail page for one product group and its variants.
Draft. Sources: Baymard checkout UX research (delivery-date and
cost-transparency findings, applied at the PDP; the cutoff-countdown
finding is consumer-retail-specific and intentionally not adopted for
this B2B storefront); canonical product format
([product-schema/](../product-schema/README.md)). Not yet Gate A
approved.

Cross-references: [backend/pdp.md](../backend/pdp.md) owns the PDP
query contract, viewer scoping and delivery estimate data. This file owns
presentation and interaction only. The list-to-PDP flow (state restore
on back navigation) is owned by [frontend/plp.md](plp.md) FR-15 and is
not restated here.

Scope: the storefront PDP for one product group. Cart, checkout and
account flows are separate feature files; the PDP only hands over to
them. The storefront sells B2B: prices, MOQ and availability are
per-account, so ordering is an authenticated-session capability.

## URL and variants

- FR-1: One PDP per product group at one canonical group URL. The
  selected variant is carried in a query parameter (`?variant=<sku>`),
  so a fully selected variant is shareable and reopens identically,
  while the anonymous static page stays one HTML document per group
  (FR-19).
- FR-2: Variant axes (`variesBy`) each render one selector (same
  pattern as PLP FR-6). Selecting values for every axis resolves one
  variant and updates the page in place: image gallery, SKU, price,
  availability, delivery estimate, pack-size/MOQ. No page reload.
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

## Price and cost transparency

- FR-7: The price shown is the selected variant's Offer with its ISO
  4217 currency (canonical schema: per-variant Offer only). Before a
  full selection, the page shows a "from" price: the facing variant's
  price per the backend rule (backend/plp.md BR-11), labeled as "from".
- FR-8: Prices render only for an authenticated merchant session.
  Anonymous visitors never see net prices in any served HTML
  (Architecture.md). Anonymous price presentation follows the PLP
  decision (frontend/plp.md Open question 1).
- FR-9: The VAT treatment of every shown price is stated next to it
  (net plus VAT rate note, per the viewer's price context), so the
  cost breakdown is never first revealed at checkout. Baymard: extra
  costs are the top abandonment driver, so cost transparency belongs
  before the buy decision, not at payment.
- FR-10: The buy box links the total-cost picture early: price with VAT
  treatment, the delivery estimate (FR-11) and a shipping-cost basis
  or calculator entry point render above the fold, not only at
  checkout.

## Delivery estimate

- FR-11: Delivery is presented as an estimated date or date range
  ("Delivery December 3" / "December 3-5"), never as a bare speed label
  ("2 business days") the user must convert. Estimates come from the
  PDP query (backend BR-6) computed server-side in the viewer's
  timezone; the page performs no timezone math. No order-cutoff
  countdown: buyers on B2B accounts plan purchases, they do not chase
  same-day dispatch.
- FR-12: Estimates state their scope: advisory at the PDP, revalidated
  in the cart and at checkout (cart/checkout feature files own that
  revalidation; the PDP never presents itself as the final promise).

## Buy box

- FR-13: The quantity input steps in the selected variant's pack size
  and enforces its MOQ before add-to-cart. The constraint (pack size,
  MOQ) is visible next to the quantity input, sourced from backend
  BR-7; it is never discovered as a cart error afterwards.
- FR-14: Add-to-cart keeps the visitor on the PDP: inline confirmation
  and an updated cart indicator (item count, line total), never a
  navigational redirect to the cart page.
- FR-15: An out-of-stock selected variant renders an honest unbuyable
  state: no add-to-cart, no fabricated urgency. Low-stock messaging
  renders only from real data (backend BR-9); scarcity without data
  behind it is a defect.
- FR-16: The buy box (quantity, add-to-cart) renders only for an
  authenticated merchant session. Anonymous visitors see an
  authenticate CTA in its place; anonymous add-to-cart is not a
  feature. Prices, MOQ and availability are per-account, so an
  anonymous order line would carry no meaningful data.

## EU B2C disclosures (full display is PDP scope)

- FR-17: The PDP displays the full disclosure set from the canonical
  format: material composition full text matching the physical label
  wording, the statutory 2-year guarantee plus any commercial
  guarantee with its scope and duration, and the Digital Product
  Passport link with its identifier. Shapes and semantics in
  [product-schema/](../product-schema/README.md); linked, not restated.
- FR-18: Variant-level overrides (`additionalProperty`) replace the
  group value wherever displayed; an override is surfaced, never hidden
  behind the group value.

## Crawlability and performance

- FR-19: Anonymous PDPs are static-first, server-rendered; merchant
  sessions with prices render per request, per Architecture.md. Net
  prices never appear in statically cached HTML.
- FR-20: The PDP embeds schema.org structured data generated from the
  canonical format: the group as one product with per-variant offers and
  `variesBy`, consistent with the variant-aware feed requirement in
  [product-schema/README.md](../product-schema/README.md) and PLP FR-24.
- FR-21: A failed PDP query shows a retry affordance and the last
  rendered state, not a blank error page; a degraded (stale-label)
  response renders labeled as degraded.

## Accessibility

- FR-22: Variant selectors, gallery, quantity and add-to-cart are
  keyboard operable. On variant switch, the changed price/availability
  region is announced (focus or ARIA live), so the update is
  perceivable without sight.

## Out of scope

- Cart, checkout and their cost/delivery revalidation (separate feature
  files).
- Anonymous add-to-cart and price-less cart lines (dropped: ordering is
  a per-account capability, FR-16).
- Product reviews, ratings, Q&A (no data source in the platform yet).
- Recommendations, recently viewed, cross-sell bundles.
- Wishlist and price alerts.
- Order-cutoff countdowns and same-day-dispatch urgency patterns
  (consumer-retail pattern, not applicable to B2B purchasing).

## Open questions

1. Is lead-time display per variant needed beyond in/out of stock, and
   with what granularity?
