# Cart — frontend requirements

Approved at Gate A (requirements chat, 2026-12-25). Cross-references:
[backend/cart.md](../backend/cart.md) owns identity, validation,
pricing, state.

- FR-1: The cart page renders per request (viewer-specific content,
  selective SSR per Architecture.md).
- FR-2: A line row shows image, group name, variant attributes, SKU,
  unit price in the viewer's context, quantity control, line total.
- FR-3: A MOQ or pack-size violation renders inline on its line with
  the required multiple.
- FR-4: The cart page shows the subtotal.
- FR-5: The cart page shows no VAT.
- FR-6: An anonymous visitor sees list prices with a "create an account
  for your price" CTA, consistent with the PDP.
- FR-7: A quantity change or delete updates the row immediately; a
  validation error re-renders the cart from server state.
- FR-8: The checkout CTA is disabled only when the cart is empty.

## Out of scope
Cross-sell, promotions, coupon codes.
