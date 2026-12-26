# Requirements

## Canonical documents

- `STANDARD.md` — the ISO-informed requirements and ambiguity policy
- `TEMPLATE.md` — the mandatory blank feature structure
- `rules/ambiguity.yml` — starter machine-readable filtering rules

These documents govern all new and rewritten requirements. The filename and
layout are local conventions; the policy, not the filename, is authoritative.

## Start a feature

1. Copy `TEMPLATE.md` to the appropriate surface path and assign a feature ID.
2. Record sources as `[I-n]` and reusable architecture boundaries as `[B-n]`.
3. Complete every applicable boundary section and write atomic requirements
   with verification methods.
4. Apply `STANDARD.md` and `rules/ambiguity.yml`. Record whether checks were
   manual or automated; do not claim unavailable CI checks passed.
5. Resolve every error and review finding and close all open questions.
6. Open a pull request for human baseline approval. Record the approved
   commit SHA and status in the register below.

Implementation does not start from a draft or an unapproved baseline.
Approved baselines change only through a new reviewed pull request and
impact analysis.

## Status model

- `draft` — incomplete or still being elicited
- `in_review` — complete enough for formal review, with findings resolved or
  explicitly under review
- `approved` — human-approved baseline with a recorded commit SHA
- `superseded` — replaced by a newer approved baseline

## Existing feature files

The files below are retained unchanged for reference. Their previous draft
or approved labels predate `STANDARD.md` and are not approvals under it.
Rewrite them from `TEMPLATE.md` and approve a new baseline before using them
for implementation.

| Feature | Frontend | Backend or shared contract | State under this standard |
|---|---|---|---|
| PLP | [frontend/plp.md](frontend/plp.md) | [backend/plp.md](backend/plp.md) | Legacy; rewrite required |
| PDP | [frontend/pdp.md](frontend/pdp.md) | [backend/pdp.md](backend/pdp.md) | Legacy; rewrite required |
| Cart | [frontend/cart.md](frontend/cart.md) | [backend/cart.md](backend/cart.md) | Legacy; rewrite required |
| Checkout | [frontend/checkout.md](frontend/checkout.md) | [backend/checkout.md](backend/checkout.md) | Legacy; rewrite required |
| Product schema | — | [product-schema/README.md](product-schema/README.md) | Legacy; rewrite required |

## Approved baseline register

| Feature ID | Specification | Baseline commit | Status |
|---|---|---|---|
| — | No baselines approved under `STANDARD.md` yet | — | — |

## Organisation

- `frontend/` contains storefront presentation and interaction requirements.
- `backend/` contains service-side behaviour and interface requirements.
- `product-schema/` contains shared contract material.
- Each surface owns its requirements; cross-references identify the
  authoritative owner instead of duplicating text.
- Shared contracts are linked, never restated.
- The search capability is called **the search service**; vendor names do not
  enter capability requirements.
