# Composable Commerce

A headless B2B commerce platform developed through browser-based,
specification-driven work, isolated coding sessions, and deterministic
quality gates. The project is currently building its requirements and
delivery skeleton; no service has been delivered.

## Current phase

This pass defines the requirements governance skeleton only:

- `requirements/STANDARD.md` is the canonical requirements policy.
- `requirements/TEMPLATE.md` is the blank feature template.
- `requirements/rules/ambiguity.yml` contains the starter filtering rules.
- Existing files under `.ai/prompts/` and the existing feature specifications
  are retained unchanged for later migration or rewriting.
- Skills, hooks, workflows, application code, and the filtering linter are
  not changed or added in this phase.

Existing feature files are reference material, not approved baselines under
the new standard. New implementation waits for a requirement baseline that
has been rewritten, reviewed, and approved under `requirements/STANDARD.md`.

## Architecture

Stateless, standalone services communicate through events and published
`schema.json` contracts. They share no code or module. Data is partitioned
into one database schema and DB role per service; cross-service tables,
foreign keys, and queries are prohibited.

| Service | Responsibility | Publishes | Consumes |
|---|---|---|---|
| Catalog | Products/variants, search docs, signed prices | `ProductUpdated` | — |
| Merchant | B2B accounts, CVR + VIES validation, discounts | `MerchantApproved` | — |
| Checkout | Cart validation (MOQ, pack sizes), VAT, order creation | `SalesOrderPlaced` | — |
| SalesOrder | Order ledger, state machine | `SalesOrderInvoiced`, `SalesOrderRequiresManualAction` | `SalesOrderPlaced` |
| Accounting | Invoice sync, idempotency, manual-action handling | — | `SalesOrderPlaced` |
| Notification | Alerts for manual-action orders | — | `SalesOrderRequiresManualAction` |

The storefront is headless: static-first with selective server rendering and
HMAC-signed requests through one gateway. Net prices never render for
anonymous visitors. Frontend types are generated from service contracts so
contract drift fails the build.

See `docs/Architecture.md` for the technical boundaries.

## Requirements governance

New requirements are informed by
[ISO/IEC/IEEE 29148](https://www.iso.org/obp/ui/es/#!iso:std:72089:en)
and the local rules in `requirements/STANDARD.md`. This is an ISO-informed
process, not a claim of formal conformity.

The local quality gate adds robust ambiguity filtering:

- Binding requirements use `shall` and an observable result.
- `should` is prohibited in normative requirements.
- `may` is allowed only for an explicit permission with a defined boundary.
- Filtering is scoped to normative sections, with informative discussion
  treated separately.
- Findings are returned to the author; automation never guesses or silently
  rewrites requirements.
- Every requirement has a unique ID, source, boundary, and verification
  method, with traceability in both directions.

The machine-readable starter list supports the policy; it does not replace
human review or the other 29148 quality characteristics.

## Target delivery flow

```text
Stakeholder inputs
  -> requirements collaboration with the human owner
  -> feature draft from requirements/TEMPLATE.md
  -> structure, boundary, ambiguity, and traceability checks
  -> human approval of a versioned requirements baseline
  -> independent verification derivation in a fresh sandbox
  -> isolated implementation on one feature branch
  -> independent verification of the integrated change
  -> required CI checks and guarded delivery
  -> operational feedback and reviewed improvement proposals
```

Only the documentation and rules skeleton currently exists. Until the
linter and required workflows are implemented, reviews must state that
checks were manual and must not claim that CI passed. See
`docs/Pipeline.md` for the target roles, isolation, stops, and deferred work.

## Repository map

```text
composable-commerce/
├── AGENTS.md
├── README.md
├── docs/
│   ├── Architecture.md              # Technical and data boundaries
│   └── Pipeline.md                  # Target flow and current skeleton status
├── .ai/
│   ├── conventions.md               # Shared agent enforcement rules
│   ├── prompts/                     # Existing prompts; unchanged in this phase
│   ├── vendors/                     # Authoritative external API facts
│   └── hardening/                   # Audit and escalation guidance
├── requirements/
│   ├── README.md                    # Index, status, and baseline register
│   ├── STANDARD.md                  # Canonical requirements policy
│   ├── TEMPLATE.md                  # Blank feature template
│   ├── rules/ambiguity.yml          # Starter machine-readable filter rules
│   ├── frontend/                    # Existing files; rewrite before use
│   ├── backend/                     # Existing files; rewrite before use
│   └── product-schema/              # Existing shared contract material
├── apps/                            # Planned
├── tests/                           # Planned; independently owned
├── .githooks/                       # Planned; convenience checks only
└── .github/                         # Planned; authoritative CI enforcement
```

## Deferred work

- Migrate role prompts to reviewed Mistral Skills in a later pass; do not
  change their boundaries in this skeleton pass.
- Implement the requirements linter and its tests, then add the required
  specification workflow.
- Add convenience hooks only after the canonical checks exist.
- Rewrite existing feature specifications from `TEMPLATE.md` and approve new
  baselines before implementation.
- Add application scaffolding, independent verification, delivery, and
  operational automation incrementally.
