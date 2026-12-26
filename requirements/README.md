# Requirements

## Canonical documents

- `STANDARD.md` — the ISO-informed requirements and ambiguity policy
- `TEMPLATE.md` — the mandatory blank feature structure
- `rules/ambiguity.yml` — starter machine-readable filtering rules

These documents govern all new requirements. The filename and layout are local
conventions; the policy, not the filename, is authoritative.

## Current state

No feature specifications or approved baselines exist. The legacy
`frontend/` and `backend/` specifications have been removed.

`product-schema/` is preserved as shared contract material. Its current draft
status is unchanged, and it is not an approved baseline under `STANDARD.md`.
Changes to it require a reviewed pull request and impact analysis.

## Start a feature

1. Copy `TEMPLATE.md` to a new feature path and assign a feature ID. Create
   `frontend/` or `backend/` when the feature needs that surface.
2. Record sources as `[I-n]` and reusable architecture boundaries as `[B-n]`.
3. Complete every applicable boundary section and write atomic requirements
   with verification methods.
4. The requirements Skill applies `STANDARD.md` and `rules/ambiguity.yml` and
   owns IDs, citations, vocabulary, and coverage before submission. Record
   manual or automated evidence; any finding stops the Skill and returns the
   draft to the author.
5. Resolve every error and review finding and close all open questions.
6. Open a pull request for human baseline approval. Record the approved
   commit SHA and status in the register below.
7. After approval, the planned `spec.yml` checks only baseline/register
   integrity and evidence presence. It does not repeat authoring checks or
   rewrite requirements.

Implementation does not start from a draft or an unapproved baseline.
Approved baselines change only through a new reviewed pull request and
impact analysis.

## Status model

- `draft` — incomplete or still being elicited
- `in_review` — complete enough for formal review, with findings resolved or
  explicitly under review
- `approved` — human-approved baseline with a recorded commit SHA
- `superseded` — replaced by a newer approved baseline

## Feature and baseline register

| Feature ID | Specification | Baseline commit | Status |
|---|---|---|---|
| — | No feature specifications yet | — | — |

## Organisation

- Create `frontend/` for storefront presentation and interaction requirements
  when needed.
- Create `backend/` for service-side behaviour and interface requirements when
  needed.
- `product-schema/` contains the preserved shared contract material.
- Each surface owns its requirements; cross-references identify the
  authoritative owner instead of duplicating text.
- Shared contracts are linked, never restated.
- The search capability is called **the search service**; vendor names do not
  enter capability requirements.
