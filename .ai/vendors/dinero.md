# Dinero

## Identity
Visma Dinero, Danish bookkeeping for small businesses. Used by the
Accounting service for invoice sync: one invoice per sales order,
created, booked, payment-registered from SalesOrderPlaced data.

## Environments
- Production base URL: `https://api.dinero.dk` (verified from the
  official Postman collection, 2026-12-25).
- Sandbox/test environment: not verified; establish at the spike
  before any Accounting build session.

## Auth
- OAuth2 authorization code via Visma Connect:
  `https://connect.visma.com/connect/authorize` and
  `https://connect.visma.com/connect/token` (verified, collection).
- Scopes: `dineropublicapi:read dineropublicapi:write offline_access`
  (verified, collection).
- Every call is per organization: paths take `{organizationId}`.
- Credentials live in env (DINERO_CLIENT_ID, DINERO_CLIENT_SECRET,
  DINERO_ORGANIZATION_ID, tokens), never in this file or the repo.
- Dinero auth is NOT the HMAC X-Signature gateway scheme; the gateway
  signs storefront-to-service requests, Accounting-to-Dinero uses
  OAuth2 outbound. Never confuse the two.

## Endpoints (paths verbatim from the official Postman collection, 2026-12-25)
The collection documents paths, methods and auth only. It contains NO
request bodies and NO response fields. Every field name below the path
level is unverified until the spike; treat "verify at spike" as part of
this file.

Invoice sync flow, Accounting service scope:
- `GET/POST /v1/{organizationId}/accountingyears` — an invoice date
  outside an existing accounting year fails; the year must exist first.
- `GET/POST /v1/{organizationId}/contacts`,
  `GET/PUT/DELETE /v1/{organizationId}/contacts/{guid}` — the buyer
  must exist as a contact; we need its ContactGuid to create an
  invoice.
- `GET /v1/{organizationId}/vatTypes` — VAT types are
  organization-specific. Never hardcode a VAT type number; the mapping
  VAT-rate-to-vatType is fetched at runtime and cached per org.
- `GET /v1/{organizationId}/invoices`,
  `POST /v1/{organizationId}/invoices`,
  `GET/DELETE /v1/{organizationId}/invoices/{guid}`,
  `PUT /v1.2/{organizationId}/invoices/{guid}`,
  `POST /v1/{organizationId}/invoices/{guid}/book`,
  `POST /v1/{organizationId}/invoices/{guid}/email`,
  `POST /v3/{organizationId}/invoices/{guid}/e-invoice`,
  `POST /v1/{organizationId}/invoices/{guid}/payments`,
  `GET /v2/{organizationId}/invoices/{guid}/payments`,
  `GET /v1/{organizationId}/invoices/templates`,
  credit notes: `POST /v1/{organizationId}/sales/creditnotes` (and the
  /book, /payments set under sales/creditnotes).
- `POST /v1/{organizationId}/webhooks/subscribe`,
  `GET /v1/{organizationId}/webhooks/subscriptions`,
  `GET /v1/{organizationId}/webhooks/events` — Dinero supports
  webhooks; candidates for invoice-booked / payment-registered
  feedback into SalesOrder state.
- `GET /v1/{organizationId}/organization/verification/is-verified`.

## Behavior
- Idempotency: Dinero invoice creation is not client-token idempotent.
  Our idempotency: one order -> at most one invoice, enforced by the
  processed_events check on the Accounting side plus an external
  reference carrying our order number; a duplicate create is a bug,
  not Dinero's problem.
- Updates after booking use PUT v1.2 or credit notes; never rewrite a
  booked invoice (verify the exact allowed mutations at the spike).
- Rate limits, page sizes, timeouts: unverified; establish at the
  spike.

## Costs
Per-organization subscription to Dinero; the API adds no usage fee we
have verified. Verify at the spike.

## Evidence
- Official Postman collection "Dinero public API documentation",
  supplied 2026-12-25 (endpoints, base URL, OAuth endpoints, scopes).
- Field-level request/response shapes: UNVERIFIED. Spike requirement:
  read the official API reference for the invoice and contact models,
  record verbatim field names here before the Accounting build session
  runs. No agent invents Dinero field names; if it is not in this file,
  it does not exist.

## SalesOrder data contract (what SalesOrderPlaced must carry)
Accounting maps; it never enriches. If a field below is missing from
the SalesOrderPlaced payload, the invoice cannot be created and the
order routes to manual action. The SalesOrder requirements (not yet
written) must pin these in the event payload schema:
- Order identity: our order number (external reference on the
  invoice), placed-at timestamp.
- Buyer identity for the contact: name, address line, country code,
  CVR or EAN (B2B DK), email.
- Per line: product name, quantity, unit, unit price excluding VAT,
  discount percentage or amount, VAT rate as a business rate (the
  vatType mapping happens in Accounting, fetched per org).
- Totals: total excluding VAT, total VAT, total including VAT,
  currency (one per response, per conventions).
- Payment terms as agreed at checkout.
Every field above is business-level; the verbatim Dinero field names
are pinned at the spike and appended to this file.
