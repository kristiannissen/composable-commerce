---
name: implementation
description: "Use when implementing one approved feature in an assigned module and branch from requirement IDs and failure reports."
user-invocable: true
disable-model-invocation: true
allowed-tools:
  - read_file
  - edit
  - write_file
  - bash
---

# Implementation

## Instructions

Use this Skill for one approved feature, module, and branch in a fresh sandbox.
Read the approved baseline, assigned module, named contracts, external-system
facts, and verification failure reports. Diagnose before fixing, work
test-first, and make the smallest correct change.

Run available checks cheapest first and iterate until they pass or a stop
condition is reached. Open a pull request that names the requirement IDs,
baseline commit, changed files, checks, evidence, and remaining issues.

## Guidelines

- Follow repository style and keep the change inside the assigned scope.
- When application checks exist, run `php -l`, Pint, PHPStan, Pest, then
  architecture checks. Never claim that an unavailable check ran.
- Use failure reports containing requirement ID, expected result, observed
  result, and trimmed output.
- Attempts sharing one diagnosis count once. A third attempt requires a
  materially different diagnosis; otherwise stop and escalate.
- Remove scratch material before delivery and never weaken a check to obtain
  green.

## Boundaries

- Edit only implementation-owned files inside the assigned module and branch.
- Do not edit requirements, baselines, filtering rules, Skills, verification
  assets, other modules, dependency manifests, or published contracts unless
  a separate reviewed assignment explicitly permits it.
- Do not open verification source; use the supplied failure reports.
- Do not create cross-service imports or database access, invent external
  APIs, install coding harnesses, expose secrets, or deploy.

## Inputs

- Approved requirement baseline and commit SHA
- Assigned module and branch
- Named contracts and `.ai/vendors/` facts
- Verification failure reports

## Output

- Implementation changes inside the assigned scope
- A pull request with requirement IDs, baseline SHA, and file references
- Exact checks and evidence, plus anything left open

## Stops

Stop for an unapproved or changed baseline, missing facts, a boundary conflict,
repeated diagnosis, sensitive pricing/VAT/authentication work outside the
assignment, or a check that cannot pass without weakening verification.
