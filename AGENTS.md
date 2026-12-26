# AGENTS.md

Entry point for any agent working in this repository, regardless of whether
the session is local, browser-based, or in a cloud sandbox.

## Current phase

The repository is building a requirements and delivery skeleton. Four Skills
define the target roles; no implementation seat is active in this phase.

Read these canonical documents before acting:

- `CONTEXT.md` — index of authoritative project context
- `requirements/STANDARD.md` — requirements policy and approval rules
- `requirements/TEMPLATE.md` — mandatory feature structure
- `requirements/rules/ambiguity.yml` — starter machine-readable filters
- `.ai/conventions.md` — shared agent enforcement rules
- `.vibe/skills/` — requirements, implementation, verification, and operations
- `docs/Pipeline.md` — target flow and deferred work
- `docs/Architecture.md` — technical and data boundaries

Legacy frontend/backend specifications have been removed, and
`requirements/product-schema/` is preserved. Start new features from
`requirements/TEMPLATE.md`; no feature baseline is approved. Use only the
assigned Skill and mode in a fresh session. Do not edit your own Skill or
policy files, add hooks, or add workflows during implementation or verification.

## Requirements work

- Start from `requirements/TEMPLATE.md` and complete every applicable
  boundary section.
- Binding requirements use `shall` and an observable result. Follow the
  canonical policy for `should`, `may`, and informative text.
- Give every requirement a unique ID, source, boundary, and verification
  method. Edge cases cite their parent requirement and exact outcome.
- Apply the ambiguity rules to normative sections. Report the file, line,
  requirement ID where available, rule ID, matched text, and reason.
- Never interpret, paraphrase, or silently correct ambiguous wording. Return
  it to the requirements author.
- Do not claim that a linter or CI passed when those checks do not exist.
  Record manual checks honestly.
- Requirements authoring does not include module source, implementation
  code, migrations, or commands. Missing input goes to Open questions.
- A human approves the baseline through a reviewed pull request. An agent
  cannot approve its own output or change rules to suppress a finding.

## Hard boundaries

- Work only inside the assignment and module given by the human. Never edit
  another module, its dependency manifest, or its published contract.
- Human-owned policy, Skills, requirements, and generated fact sections are
  changed only through an explicitly assigned, reviewed documentation task.
- No cross-service imports, tables, columns, foreign keys, or queries. One
  database schema and role per service.
- No new module by hand; use `php artisan make:module <Name>` when application
  scaffolding exists.
- Never invent APIs, packages, configuration keys, or event fields. External
  API facts come only from `.ai/vendors/`; missing facts are a stop.
- The browser cloud sandbox is the runtime. Do not install external coding
  harnesses or model runtimes.

## Verification and delivery

- Never weaken, skip, mark flaky, or delete a check to obtain a green result.
- Reproduce a reported defect before fixing it and attach before/after proof.
- When application checks exist, run them cheapest first:
  `php -l -> Pint -> PHPStan -> Pest -> arch`.
- State which requirement IDs and baseline commit a change implements.
- State exactly which checks ran and their evidence. Red or unrun checks are
  not delivered as green.

## Stops

Stop and report instead of guessing when:

- A requirement is ambiguous, compound, unverifiable, or missing a boundary
- Open questions remain or a baseline has not been approved
- An event, published contract, public route, or migration needs to change
- Work touches pricing, VAT, order totals, authentication, or HMAC
- The same failure diagnosis repeats; a third attempt needs a materially
  different diagnosis or escalation
- Required external facts are absent

`I do not know` is a valid answer.

## Merge gate

Every delivered change states its requirement IDs, baseline commit, files
changed, checks and evidence, and anything left open. A change without proof
remains a draft.
