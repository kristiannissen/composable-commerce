# Checkout — frontend requirements

Approved at Gate A (requirements chat, 2026-12-25). Cross-references:
[backend/checkout.md](../backend/checkout.md) owns the payload
contract, VAT, placement semantics.

- FR-1: The checkout form fields match the backend payload exactly
  (checkout, payload section).
- FR-2: A guest types every required field.
- FR-3: An authenticated session shows the fields prefilled; every
  field stays editable.
- FR-4: The review step shows line items, subtotal, VAT, total, payment
  terms.
- FR-5: The confirm control is disabled until the T&C checkbox is
  checked.
- FR-6: An anonymous checkout shows list prices.
- FR-7: A login CTA renders at checkout entry without blocking the
  guest path.
- FR-8: A rejection reason renders on its field or line.
- FR-9: A rejection leaves all entered data in place.
- FR-10: The confirmation page shows order reference, total, payment
  terms, confirmation-email notice.
- FR-11: The confirmation page shows a manual-verification notice for a
  first-time CVR order.
- FR-12: Revisiting the confirmation URL performs a safe idempotent GET.
- FR-13: The confirm control submits one placement per order token.
- FR-14: A signature-window expiry mid-checkout refreshes without
  losing form state.

## Out of scope
Order history, invoice PDFs, account creation during checkout.
