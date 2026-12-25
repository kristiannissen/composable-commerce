# Dinero reference

The official Postman collection "Dinero public API documentation"
(`dinero_collection.json`) is the requirements reference for the
**SalesOrder** and **Accounting** modules. Dinero is the bookkeeping
system the business uses; our order and invoice data satisfies its
invoice model, so the books balance without rework.

Dinero is a **reference, not a dependent service**. No module in this
project calls Dinero at runtime: no OAuth, no API keys, no webhooks, no
`.ai/vendors/` entry. The collection defines the data shapes; it is not
an integration spec. A live integration is a Gate A decision that starts
from `.ai/vendors/TEMPLATE.md`, and it does not exist.

## How the reference constrains each module

SalesOrder requirements (`backend/salesorder.md`, not yet written):
- The order ledger stores the invoice-required data as first-class
  fields, not as a JSON blob.
- The `SalesOrderPlaced` payload carries:
  - order identity: our order number, placed-at timestamp
  - buyer identity: name, address line, country code, CVR or EAN,
    email
  - per line: product name, quantity, unit, unit price excluding VAT,
    discount, VAT rate as a business rate
  - totals: excluding VAT, VAT, including VAT, currency
  - payment terms as agreed at checkout
- A missing field makes the order a manual-action order, never a
  guessed invoice.

Accounting requirements (`backend/accounting.md`, not yet written):
- The invoice-shaped data exists per order from `SalesOrderPlaced`
  alone; Accounting derives it, it never enriches or invents values.
- VAT: Dinero vatType numbers are organization-specific; the mapping
  from our business VAT rates to the organization's vatType list is an
  accountant's decision stored as configuration, never hardcoded.
- Idempotency: one order produces one invoice record; redelivery of
  `SalesOrderPlaced` is a no-op (processed_events, conventions.md).
- The bookkeeping follows the flow the collection shows: accounting
  year exists for the date, contact exists for the buyer, invoice
  created, booked, payments registered. In our system these are states
  and records, not API calls.

## Evidence
- `dinero_collection.json`: official Postman collection, supplied
  2026-12-25. It documents paths, methods and auth; it contains no
  request bodies and no response fields.
- Field-level claims about Dinero exist nowhere in this repo. When the
  Accounting requirements are written, exact field names come from the
  official API reference and are recorded here, verbatim, or they are
  not recorded.
