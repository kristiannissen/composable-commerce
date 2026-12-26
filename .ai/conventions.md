# Conventions — hard rules for every agent

These rules apply to every role and session. Breaking them is a failed run.

## Role guides

- `.vibe/skills/` contains four guides: requirements, implementation,
  verification, and operations. Use only the assigned Skill and mode in a
  fresh session.
- Verification `derive` and `verify` modes, and operations `triage` and
  `learn` modes, never share a session with implementation.
- Skill instructions and `allowed-tools` declarations do not widen session or
  repository permissions.

## Shape

- Standalone services speak only through events. No shared code or Shared
  module.
- A service knows a dependency only through its `schema.json`. Generated
  types, never imports.
- One DB schema per service; its connection reaches only that schema.
- Cross-cutting behaviour belongs to a concrete service or infrastructure.

## Events

- Publish only from the module's mapped class. Every published event has an
  outbox row in the same transaction.
- Every listener checks `processed_events` first. Duplicate delivery is a
  no-op.
- Event names use `<Thing><PastTense>`. Payloads match the published
  `schema.json` version.

## HTTP

- Routes live under `api/<slug>` and are named `<slug>.<action>`. New public
  routes require approval.
- Request signing uses the documented `X-Signature` format: `t=<unix-ts>`,
  `v1=HMAC-SHA256` over `t + '.' + raw body`. Verify with `hash_equals` and a
  five-minute window. Never invent a signing format.
- HMAC is verified before a controller runs. Nothing trusts the client.
- External calls use only `.ai/vendors/<system>.md`. Missing documentation is
  a stop.

## Requirements standard

- `requirements/STANDARD.md` is the canonical policy;
  `requirements/TEMPLATE.md` is the mandatory structure;
  `requirements/rules/ambiguity.yml` contains the starter filters. Do not
  maintain a competing word list here.
- IDs, citations, vocabulary, and coverage are requirements Skill exit
  criteria. Future `spec.yml` checks only baseline/register integrity and
  evidence presence; it does not repeat authoring checks or rewrite requirements.
- Binding requirements use `shall` and an observable result. `should` is
  prohibited in normative text. `may` requires an explicit permission and
  boundary.
- Filtering applies to normative headings. Informative text is exempt unless
  it states a mandatory observable behaviour.
- An `error` finding blocks submission and approval. A `review` finding
  requires explicit resolution before approval.
- Report the file, line, requirement ID where available, rule ID, matched
  text, and reason. Never interpret, paraphrase, or automatically correct a
  finding.
- One ID contains one obligation. Every requirement has a source, boundary,
  and verification method; every edge case cites its parent and exact result.
- Open questions must be resolved before baseline approval. Agents cannot
  approve their own output or alter rules to suppress findings.

## Requirements authoring

- Requirements authoring produces specification text only: no implementation
  code, migrations, or commands.
- A requirements session sees only its named inputs. Module source never
  reaches requirements authoring.
- Specifications state required behaviour and boundaries, not instructions
  addressed to an agent.
- Approved baselines are human-owned and immutable except through a new
  reviewed pull request.

## Verification

- Verification derivation is independent of implementation and starts from
  the approved requirement IDs.
- The Coder works from failure reports and never edits verification assets to
  obtain green.
- Never weaken, skip, mark flaky, or delete a test or check.
- When application checks exist, run them cheapest first:
  `php -l -> Pint -> PHPStan -> Pest -> arch`.
- Attempts sharing one diagnosis count once. A third run needs a materially
  different diagnosis; otherwise stop and report.

## Honesty

- `I do not know` and `this is not in my inputs` are valid answers.
- Every claim is checkable or identified as an opinion.
- Do not claim that a linter, workflow, or test ran when it does not exist or
  was not executed.
- Money, VAT, authentication, and events receive explicit re-checking before
  completion is claimed.

## Improvement

- Add only what the current module needs.
- When the same failure repeats, propose a check or policy line through a
  reviewed pull request. Agents do not activate their own improvements.
