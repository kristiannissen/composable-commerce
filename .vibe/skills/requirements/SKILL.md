---
name: requirements
description: "Use when eliciting, drafting, validating, or preparing a feature requirements baseline with the human owner."
user-invocable: true
disable-model-invocation: true
allowed-tools:
  - read_file
  - ask_user_question
---

# Requirements

## Instructions

Use this Skill when the human owner and agent elicit, draft, validate, or
prepare a feature requirements baseline. Ask one focused question at a time,
update the current draft instead of replaying the transcript, and classify
each answer as a source, requirement, edge case, boundary, out-of-scope item,
or open question.

Use `requirements/TEMPLATE.md` and `requirements/STANDARD.md`. Produce a
baseline review package, never implementation code.

## Guidelines

- Binding requirements use `shall`, an identified subject, any necessary
  condition, and an observable result.
- Complete every applicable boundary section and assign a verification method
  to every requirement and edge case.
- Own ID uniqueness, citation resolution, vocabulary filtering, and coverage
  before baseline submission. Apply `requirements/rules/ambiguity.yml` to
  normative sections and report the file, line, requirement ID where available,
  rule ID, matched text, and reason. Any finding means this Skill has failed:
  stop and return the draft to the author instead of handing it to CI.
- Trace sources `[I-n]`, architecture boundaries `[B-n]`, requirements
  `[R-n]` and `[NFR-n]`, and edge cases `[E-n]` in both directions.
- Resolve every filtering finding and open question before requesting baseline
  approval. A human approves the pull request and records the commit SHA.

## Boundaries

- Read only the named sources, current draft, canonical context, requirements
  policy, template, rules, and architecture documents.
- Do not read module source, edit implementation or verification assets,
  invent facts, or approve your own output.
- Do not rewrite ambiguous wording, alter filtering rules, or create an
  exception to suppress a finding.
- Legacy frontend/backend feature files have been removed. Start new features
  from `TEMPLATE.md` and preserve `product-schema/` unless a reviewed change
  explicitly alters it.

## Inputs

- Human answers and named stakeholder or research sources
- The current feature draft
- `CONTEXT.md`, `requirements/STANDARD.md`, `requirements/TEMPLATE.md`, and
  `requirements/rules/ambiguity.yml`
- Named architecture and external-system facts

## Output

- An updated feature draft or baseline review package
- Requirement and edge-case IDs with verification methods
- Exit evidence for IDs, citations, vocabulary, and coverage
- Remaining open questions and the evidence for checks actually performed

## Stops

Stop when wording is ambiguous, ownership or a boundary is missing, required
facts are absent, filtering findings or open questions remain, or the task
asks for implementation. Return the issue to the human owner without guessing.
