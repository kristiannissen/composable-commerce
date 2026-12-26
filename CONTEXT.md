# Project Context

Canonical index for the requirements and delivery skeleton. Only the documents
linked here are authoritative for their respective areas. Legacy
frontend/backend specifications have been removed; `requirements/product-schema/`
is preserved, and new features start from `requirements/TEMPLATE.md`.

## Requirements

- [Requirements standard](requirements/STANDARD.md) — ISO-informed qualities,
  obligation language, ambiguity filtering, boundaries, and baseline control
- [Feature template](requirements/TEMPLATE.md) — mandatory feature structure
- [Ambiguity rules](requirements/rules/ambiguity.yml) — starter machine-readable
  filtering policy
- [Requirements index](requirements/README.md) — feature status and approved
  baseline register
- [Product schema](requirements/product-schema/README.md) — preserved shared
  contract material

## Design and process

- [Technical architecture](docs/Architecture.md) — services, contracts, data,
  HTTP, storefront, and testing boundaries
- [Delivery pipeline](docs/Pipeline.md) — target flow, roles, isolation, stops,
  and deferred automation

## Agent operation

- [Agent entry rules](AGENTS.md)
- [Shared conventions](.ai/conventions.md)
- [Requirements Skill](.vibe/skills/requirements/SKILL.md) — elicitation,
  drafting, validation, and baseline preparation with the human owner
- [Implementation Skill](.vibe/skills/implementation/SKILL.md) — one approved
  feature in an assigned module and branch
- [Verification Skill](.vibe/skills/verification/SKILL.md) — independent
  `derive` and `verify` modes in separate fresh sessions
- [Operations Skill](.vibe/skills/operations/SKILL.md) — `triage` and `learn`
  modes for operational feedback and reviewed improvement proposals
- [External-system fact template](.ai/vendors/TEMPLATE.md)

## Current status

The repository defines four Skills and the requirements rules skeleton. The
linter, required workflows, hooks, application, and operational automation are
not implemented. No feature specifications or approved baselines exist; see
the register in `requirements/README.md`.
