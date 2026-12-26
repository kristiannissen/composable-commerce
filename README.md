# Composable Commerce

A headless B2B commerce platform developed through **specification-driven
development (SDD)**, browser-based agent sessions, and deterministic quality
gates. The repository currently contains the requirements and delivery
skeleton; no service has been delivered.

## Current phase

The repository contains the requirements governance skeleton and four role
Skills:

- `requirements/STANDARD.md` is the canonical requirements policy.
- `requirements/TEMPLATE.md` is the blank feature template.
- `requirements/rules/ambiguity.yml` contains the starter filtering rules.
- `.vibe/skills/` contains requirements, implementation, verification, and
  operations. Verification and operations use explicit modes in fresh sessions.
- `.ai/` contains only shared conventions and external-system fact guidance;
  superseded prompts and standalone audit material have been removed.
- The linter, hooks, workflows, application code, and operational automation
  remain deferred.

Legacy frontend/backend feature specifications have been removed.
`requirements/product-schema/` is preserved as shared contract material. No
feature specifications or approved baselines exist; start new features from
`requirements/TEMPLATE.md` and approve them under `requirements/STANDARD.md`.
Implementation waits for a new approved baseline.

## Repository organisation

The repository separates **intent**, **technical design**, **agent behaviour**,
and **implementation**:

| Path | Purpose |
|---|---|
| `CONTEXT.md` | Canonical index of authoritative project context and role guides. |
| `requirements/` | Feature intent, boundaries, approval status, and traceability. Start with `STANDARD.md`, `TEMPLATE.md`, and `README.md`. |
| `requirements/rules/` | Versioned, machine-readable rules shared by reviewers, Skills, and future CI checks. |
| `requirements/product-schema/` | Preserved shared product contract material. |
| `docs/Pipeline.md` | The target SDD workflow, role boundaries, sandbox isolation, stops, and deferred automation. |
| `docs/Architecture.md` | The sole detailed technical architecture reference: services, contracts, data, HTTP, storefront, and testing. |
| `.vibe/skills/` | Four role guides: requirements, implementation, verification, and operations. |
| `AGENTS.md` | Entry rules for any agent working in the repository. |
| `.ai/conventions.md` | Shared enforcement rules covering architecture, requirements, verification, and honest reporting. |
| `.ai/vendors/` | Authoritative facts about external APIs; agents must not invent missing facts. |
| `apps/` and `tests/` | Planned application and independently owned verification assets. |
| `.githooks/` and `.github/` | Planned convenience hooks and authoritative CI enforcement. |

Start with [CONTEXT.md](CONTEXT.md) for the canonical document index. Read
[the technical architecture](docs/Architecture.md) for system design and
[the delivery pipeline](docs/Pipeline.md) for the process in detail.

## Why spec-driven development

AI can produce implementation quickly, but that speed also amplifies unclear
intent. SDD moves the decisive work upstream: agree **what must be true**, who
owns it, and how it will be verified before implementation starts.

1. **Intent before implementation.**
   Requirements are informed by
   [ISO/IEC/IEEE 29148](https://www.iso.org/obp/ui/es/#!iso:std:72089:en):
   necessary, unambiguous, singular, verifiable, feasible, and traceable.
   The human owner collaborates on intent and approves a versioned baseline.
   This is an ISO-informed process, not a claim of formal conformity.

2. **Boundaries before generation.**
   Every feature defines its actors, ownership, inputs and outputs, data,
   dependencies, failure behaviour, consistency, measurable limits, and
   out-of-scope behaviour. These boundaries reduce the gaps that an agent
   would otherwise fill with guesses. An out-of-scope list alone is not
   enough; interfaces and owners must also be explicit.

3. **Clear obligations with ambiguity control.**
   Binding requirements use `shall` and an observable result. `should` is
   prohibited in normative requirements, and `may` is reserved for explicit
   permissions. Scoped ambiguity filtering supports the standard; it does not
   replace human review or the other requirement qualities. Findings return
   to the author rather than being silently rewritten by automation.

4. **Independent verification and traceability.**
   Requirement IDs connect sources and boundaries to verification assets,
   implementation, and acceptance evidence. Verification derivation is blind
   to the implementation, and a separate verifier checks the integrated
   change. No agent grades its own work.

5. **Isolation with deterministic enforcement.**
   Each task receives a fresh sandbox and branch. Reviewed Git artefacts are
   the hand-off between roles. Skill instructions guide behaviour, while
   sandbox scope, protected paths, CODEOWNERS, and required CI checks enforce
   the boundaries.

6. **Learning through reviewed change.**
   Verification and operational feedback can propose improvements to
   requirements, rules, tests, or Skills. Repeated failures earn deterministic
   checks, but agents never activate their own improvements.

## Target delivery flow

```text
Stakeholder inputs
  -> requirements collaboration with the human owner
  -> feature draft from requirements/TEMPLATE.md
  -> requirements Skill exit checks for IDs, citations, vocabulary, and coverage
  -> human approval of a versioned requirements baseline
  -> planned spec.yml submission-integrity check only
  -> independent verification derivation in a fresh sandbox
  -> isolated implementation on one feature branch
  -> independent verification of the integrated change
  -> required CI checks and guarded delivery
  -> operational feedback and reviewed improvement proposals
```

The requirements Skill owns authoring quality. Future `spec.yml` checks only
baseline/register integrity and evidence presence; it does not repeat authoring
checks or rewrite requirements.

The current skeleton does not execute this flow. Until the linter and required
workflows exist, reviews must state that checks were manual and must not claim
that CI passed.

## Deferred work

- Refine the four Skills from real usage without merging implementation and
  independent verification into one session.
- Implement the submission-integrity linter and `spec.yml` without duplicating
  Skill authoring checks.
- Add convenience hooks only after the canonical checks exist.
- Create new feature specifications from `TEMPLATE.md` and approve baselines
  before implementation.
- Add application scaffolding, independent verification, delivery, and
  operational automation incrementally.
