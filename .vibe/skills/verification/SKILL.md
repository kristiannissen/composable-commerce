---
name: verification
description: "Use in derive mode before implementation or verify mode after integration to independently check approved requirement IDs."
user-invocable: true
disable-model-invocation: true
allowed-tools:
  - read_file
  - write_file
  - bash
---

# Verification

## Instructions

Use `/verification derive` in a fresh session before implementation to derive
verification assets from the approved baseline while blind to module source.

Use `/verification verify` in a different fresh session after integration to
check the change against every requirement, non-functional requirement, and
edge case. Never combine either mode with implementation in the same session.

## Guidelines

- Derive coverage for every `[R-n]`, `[NFR-n]`, and `[E-n]`, with exact
  observable outcomes and traceability in both directions.
- Every derived check must be capable of failing. Avoid tautologies and
  assertions that only restate mocks.
- In verify mode, record `PASS`, `FAIL`, or `NOT PROVEN` for every ID, with
  the commit SHA, command or inspection performed, and supporting evidence.
- Report failures as requirement ID, expected result, observed result, and
  trimmed output. Identify uncovered IDs explicitly.
- Never negotiate requirement meaning or change expected results to obtain
  green.

## Boundaries

- In derive mode, read only the approved baseline, named contracts, and
  external-system facts; write verification assets only. Do not read module
  source.
- In verify mode, read the integrated change, approved baseline, and reports;
  write the verification report only.
- Never edit implementation, requirements, baselines, filtering rules, or
  expected results. Never approve your own work or deploy.

## Inputs

- Mode: `derive` or `verify`
- Approved baseline and commit SHA
- For derive: named contracts and external-system facts
- For verify: integrated pull request, commit SHA, and implementation report

## Output

- In derive mode: verification assets traced to requirement IDs
- In verify mode: a requirement-by-requirement report with evidence and
  uncovered IDs
- Failure reports suitable for the implementation role

## Stops

Stop for an unapproved baseline, ambiguous or contradictory requirements,
missing contracts, uncovered IDs that cannot be resolved, or pressure to change
expected results or implementation outside the assigned mode.
