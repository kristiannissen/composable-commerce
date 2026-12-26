# Requirements Standard

## Purpose and status

This is the canonical policy for new and rewritten requirements in this
repository. It is informed by
[ISO/IEC/IEEE 29148](https://www.iso.org/obp/ui/es/#!iso:std:72089:en)
and adds the project-specific boundary and ambiguity rules below.

This is an ISO-informed working standard, not a claim of formal ISO
conformity. `TEMPLATE.md` is a local template, not a standard artefact.
Legacy frontend/backend feature files have been removed; `product-schema/` is
preserved as shared contract material. New feature files must follow this
policy; see `README.md`.

## Document classes and filtering scope

Every feature file uses the headings in `TEMPLATE.md`. The headings listed
under `scope.normative_headings` in `rules/ambiguity.yml` contain binding
obligations, constraints, or verification criteria. The headings listed
under `scope.informative_headings` provide background or governance
information.

Filtering applies to normative headings. Informative headings are exempt
unless a sentence contains `shall` or otherwise states a mandatory
observable behaviour; that sentence is treated as normative and must move
to the appropriate normative section.

## Obligation language

- A binding requirement uses **shall**, an identified subject, any necessary
  condition, and an observable result.
- **Should** is prohibited in normative text. It may appear in informative
  recommendations.
- **May** is permitted only for an explicit permission with a defined
  boundary. It must not hide an unresolved decision or optional behaviour.
- **Might** and **could** are prohibited in normative text.
- Normative boundary facts such as ownership, scope, and interface shape are
  stated declaratively. Every behavioural obligation uses `shall`;
  present-tense narrative must not disguise a binding requirement as
  informative text.

Using `shall` does not make a requirement acceptable by itself. Vague,
compound, unverifiable, or untraceable wording still fails this standard.

## Robust ambiguity filtering

The starter rules live in `rules/ambiguity.yml` and are applied
case-insensitively as whole words or phrases, not arbitrary substrings.

- An `error` finding stops the requirements Skill and blocks baseline
  submission.
- A `review` finding requires explicit resolution before baseline submission;
  an unresolved review finding blocks approval.
- A finding reports the file, line, requirement ID where available, rule ID,
  matched text, and reason.
- The author resolves the meaning. Automation must not interpret, paraphrase,
  or silently rewrite the requirement.
- The starter list is not exhaustive. New rules are added through reviewed
  pull requests when real ambiguity repeats; the list is not expanded
  speculatively.

IDs, citations, vocabulary, and coverage are requirements Skill exit criteria.
Future `spec.yml` checks only baseline/register integrity and evidence presence;
it does not repeat these authoring checks or rewrite requirements. Defects
reaching CI are escalated as Skill failures.

A requirement must define any measurement that matters, including the
metric, threshold, unit, load or operating conditions, and verification
method. Words such as `fast`, `normal`, `many`, or `appropriate` therefore
cannot carry an unexamined requirement.

### Exceptions

Exceptions are exceptional and require a `Filtering exceptions` table in
the feature file. Each row names the rule ID, requirement ID, justification,
and approver. The exception is reviewed in the same pull request that
approves the baseline and is revisited whenever that requirement changes.
Inline suppression comments are not permitted.

## Requirement quality and traceability

Each requirement must be necessary, unambiguous, singular, verifiable,
feasible, and traceable. The complete specification must also be consistent
and free of unresolved contradictions.

- Functional requirements use `[R-n]`; non-functional requirements use
  `[NFR-n]`; edge cases use `[E-n]`.
- Sources use `[I-n]`; reusable architecture boundaries use `[B-n]`.
- IDs are unique within a feature. The feature ID plus the local ID forms
  the full reference.
- Each `[E-n]` cites its parent requirement and states an exact observable
  outcome.
- One ID contains one obligation. Independently verifiable behaviours joined
  by `and` or `or` are split.
- Every requirement and edge case names a verification method: test,
  inspection, analysis, or demonstration, plus its acceptance evidence.
- Traceability works in both directions: every source and boundary is
  accounted for, and every requirement has verification evidence.

Requirements state required behaviour rather than prescribing implementation.
A technical interface or architecture constraint may be normative when its
owner and reason are explicit.

## Mandatory boundaries

A feature is incomplete until `TEMPLATE.md` defines, as applicable:

- Scope, actors, and permissions
- Responsibility and ownership boundaries
- Inputs, outputs, and error contracts
- Data ownership, privacy, and retention
- Dependencies, failures, timeouts, and retries
- Consistency and transaction boundaries
- Measurable non-functional requirements
- Out-of-scope behaviour

`Out of scope` does not substitute for defining an interface or owner.
Cross-references identify the authoritative owner instead of duplicating
requirements.

## Approval and baseline control

Statuses are `draft`, `in_review`, `approved`, and `superseded`.

- Approval requires all mandatory sections, no open questions, resolved
  filtering findings, and complete requirement-to-verification traceability.
- A human approves the baseline through a reviewed pull request. An agent
  cannot approve its own output or change the filtering rules to make a
  finding disappear.
- The approved commit SHA is recorded in `requirements/README.md`.
- Implementation does not start from a draft or an unapproved baseline.
- An approved baseline is immutable. Changes require a new reviewed pull
  request, impact analysis, and revalidation of affected downstream artefacts.

## Current skeleton boundary

The policy, template, machine-readable starter rules, and four role Skills are
defined. Requirements Skill evidence is currently manual. The
submission-integrity `spec.yml`, hooks, application, and operational automation
are not yet implemented. Reviews must record manual Skill checks and must not
claim that CI passed.
