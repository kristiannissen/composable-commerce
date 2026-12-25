# Cart — backend requirements

Cart lifecycle, validation, pricing. Owned by the Checkout service.
Approved at Gate A (requirements chat, 2026-12-25). Sources: requirements
chat 2026-12-25 (DK B2B legal list: momsbekendtgørelsen § 58,
renteloven § 3a); Architecture.md.

Cross-references: [frontend/cart.md](../frontend/cart.md) owns
presentation. [backend/checkout.md](checkout.md) owns order placement,
revalidation at placement, VAT, order creation.

## Cart identity
- BR-1: Cart routes live under api/checkout, reachable only through the
  gateway with X-Signature verification (conventions.md).
- BR-2: An anonymous cart is keyed to the signed session token.
- BR-3: An authenticated cart is keyed to the merchant account.
- BR-4: An untouched cart is deleted 14 days after its last mutation.

## Lines
- BR-5: A cart line carries a variant SKU with a quantity.
- BR-6: Adding a variant SKU already present in the cart raises that
  line's quantity.
- BR-7: Every cart mutation response returns the full current cart.
- BR-8: A line addition for a variant missing from the viewer's catalog
  context fails with reason sku_unavailable.
- BR-9: A line quantity below the product's MOQ fails with reason
  moq_not_met; the response carries the MOQ.
- BR-10: A line quantity breaking the product's pack-size multiple fails
  with reason pack_size_not_met; the response carries the multiple.
- BR-11: Concurrent line updates apply last-write-wins per line.

## Prices, totals
- BR-12: A cart line stores no price; line prices resolve from the
  catalog contract at response time.
- BR-13: An anonymous viewer's line prices are list prices.
- BR-14: An authenticated viewer's line prices are list prices minus the
  account's merchant discount.
- BR-15: A line net equals unit price x quantity, rounded half-up to 2
  decimals.
- BR-16: The subtotal equals the sum of line nets.
- BR-17: The cart response carries no VAT; VAT is computed at placement
  (checkout, VAT section).

## Authentication transition
- BR-18: On authentication, an anonymous cart with lines merges into the
  account cart; quantities add per SKU.
- BR-19: On authentication, an empty anonymous cart leaves the account
  cart unchanged.

## Edge cases
- E-1 (BR-4): a session token returning after expiry receives a new,
  empty cart.
- E-2 (BR-11): two concurrent updates to one line leave the later write
  in place; both responses return the current cart state.

## Out of scope
Merge-conflict UI, saved carts, promotions, coupons, cross-sell.
