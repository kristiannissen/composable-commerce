# Checkout (order placement) — backend requirements

Order placement owned by the Checkout service; confirmation email owned
by the Notification service. Approved at Gate A (requirements chat,
2026-12-25). Sources: requirements chat 2026-12-25 (DK B2B legal list:
momsbekendtgørelsen § 58 invoice fields, renteloven § 3a 30-day cap,
bogføringsloven retention, GDPR purpose limitation); Architecture.md.

Cross-references: [frontend/checkout.md](../frontend/checkout.md).

## Payload — one shape for every session type
- BR-1: Placement accepts one payload shape for every session type.
- BR-2: The payload carries company name, CVR, invoice address, contact
  name, email, phone, accepted T&C version, client order token.
- BR-3: The payload accepts a delivery address; a missing delivery
  address defaults to the invoice address.
- BR-4: The payload accepts a PO reference; placement succeeds without
  one.
- BR-5: A payload with a CVR outside the 8-digit CVR format is rejected
  with reason cvr_invalid.
- BR-6: An authenticated placement prefills the payload from the
  merchant account.
- BR-7: Every order stores the full payload.
- BR-8: An authenticated order stores the merchant account reference.
- BR-9: A guest placement creates no account.

## CVR verification
- BR-10: A CVR from a previously placed order passes without manual
  verification.
- BR-11: The authenticated account's own CVR passes without manual
  verification.
- BR-12: A first-time CVR sets cvr_verification=true on the order.
- BR-13: An order with cvr_verification=true carries the flag in the
  SalesOrderPlaced payload.
- BR-14: An order with cvr_verification=true takes the
  SalesOrderRequiresManualAction path (SalesOrder state machine,
  Notification alert).
- BR-15: Every order stores its CVR verification outcome as evidence.

## Revalidation, VAT, totals
- BR-16: Placement revalidates every line: price, availability, MOQ,
  pack size.
- BR-17: The order base equals the sum of revalidated line nets.
- BR-18: The VAT equals 25% of the base, rounded half-up to 2 decimals.
- BR-19: The order total equals base + VAT.
- BR-20: The order currency is DKK.

## Invoice payment
- BR-21: The payment method on every order is invoice.
- BR-22: Placement performs no payment authorization.
- BR-23: Payment terms come from the merchant's configured default.
- BR-24: A configured default above 30 days is capped at 30 days
  (renteloven § 3a).
- BR-25: Every order stores its payment terms.
- BR-26: Reminders, interest, dunning belong to SalesOrder/Accounting,
  outside this feature.

## Placement semantics
- BR-27: A placement with a client order token seen before returns the
  original order reference.
- BR-28: A successful placement persists the order row.
- BR-29: The SalesOrderPlaced event is written to the outbox in the
  same transaction as the order row.
- BR-30: The placement response carries the order reference with the
  total.
- BR-31: The placement response carries no invoice.
- BR-32: A revalidation mismatch rejects the placement with per-line
  reasons.
- BR-33: A rejected placement persists no order row.
- BR-34: A rejected placement publishes no SalesOrderPlaced.
- BR-35: The accepted T&C version is stored on the order.

## Personal data (GDPR)
- BR-36: Contact data is processed for order fulfilment.
- BR-37: Contact data is processed for invoicing.
- BR-38: Contact data has no other processing purpose without separate
  consent.

## Confirmation email (Notification service)
- BR-39: Notification consumes SalesOrderPlaced.
- BR-40: Notification sends the buyer one confirmation email per order,
  carrying order reference, total, payment terms.
- BR-41: The confirmation email states that the invoice follows in a
  separate email.
- BR-42: A redelivered SalesOrderPlaced triggers no second email
  (idempotent consumer, conventions.md).

## Edge cases
- E-1 (BR-27): a double submit returns the same reference; exactly one
  SalesOrderPlaced exists.
- E-2 (BR-12): a first-time CVR order places with
  cvr_verification=true in the payload; the manual-action alert
  reaches a human.
- E-3 (BR-32): a price drift between review, placement rejects with
  422, reason price_changed on the affected line.
- E-4 (BR-16): a stock drop breaking MOQ rejects with 422, reason
  moq_not_met on the affected line.
- E-5 (BR-16): at 5x normal load placement latency grows; no
  revalidation check is skipped.
- E-6 (conventions.md): an expired X-Signature fails in middleware
  before any controller; the storefront refreshes the signature with
  the form state intact (Frontend FR-14).

## Out of scope
Intra-EU reverse charge, VIES, non-EU buyers (post-launch), online
payment methods, credit limits, non-DKK currencies, NemHandel/B2G
delivery (Accounting), order history, invoice rendering.
