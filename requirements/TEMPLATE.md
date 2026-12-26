# <Feature ID> — <Feature name>

Status: draft
Baseline: unassigned until approval
Owner: <authoritative service or surface>

## Sources and rationale

- [I-1] <Source, decision, research reference, or stakeholder input>
- <Rationale and background; informative only>

## Scope and actors

- Scope: <included behaviour>
- Actors: <users, services, and external systems>
- Permissions: <actor-action matrix and explicit allowed actions>

## Responsibility boundaries

- Owns: <behaviour and data owned by this feature>
- Does not own: <adjacent behaviour and its authoritative owner>
- Cross-references: <links to authoritative interface or feature documents>

## Inputs, outputs, and errors

- Inputs: <fields, actor context, preconditions, and validation rules>
- Outputs: <observable response, state change, or event>
- Errors: <status, reason code, message, and state after failure>

## Data ownership, privacy, and retention

- Data owner: <authoritative service or surface>
- Stored data: <fields and purpose>
- Derived data: <fields and authoritative source>
- Privacy and retention: <purpose limitation, access, retention, deletion>

## Dependencies, failures, and retries

- Dependencies: <required capabilities and contract versions>
- Failure behaviour: <timeout, unavailable dependency, invalid response>
- Retry and idempotency: <retry boundary, key, and duplicate behaviour>

## Consistency and transaction boundaries

- <Atomic writes, read consistency, event/outbox expectations, and recovery>

## Non-functional requirements

- [NFR-1] <component> shall <metric> <threshold and unit> under <defined
  load and operating conditions>. Verification: <method and evidence>.

## Requirements

- [R-1] <component> shall <observable result> when <condition>. Source:
  [I-1]. Boundary: [B-1]. Verification: <method and acceptance evidence>.

## Edge cases

- [E-1] (R-1): When <precondition or trigger>, <component> shall <exact
  observable outcome>. Verification: <method and acceptance evidence>.

## Verification traceability

| ID | Source or parent | Verification method | Acceptance evidence | Verification ID |
|---|---|---|---|---|
| R-1 | I-1 / B-1 | <test, inspection, analysis, or demonstration> | <expected evidence> | <assigned later> |
| NFR-1 | <source> | <method> | <expected evidence> | <assigned later> |
| E-1 | R-1 | <method> | <expected evidence> | <assigned later> |

## Out of scope

- <Excluded behaviour; name the authoritative owner when one exists>

## Filtering exceptions

None.

## Open questions

- <Unresolved question; replace this section with `None.` before approval>
