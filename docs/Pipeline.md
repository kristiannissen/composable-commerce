# Delivery pipeline

## Purpose and current status

The target is specification-driven delivery informed by ISO/IEC/IEEE 29148.
The human owner participates in requirements elicitation and baseline
approval and handles escalations. Downstream work is intended to be
automated through narrow roles, fresh sandboxes, and deterministic gates.

The repository now defines four Skills and the requirements rules skeleton.
It does not execute this pipeline. `.ai/` retains only shared conventions and
external-system fact guidance. The linter, hooks, workflows, application code,
and operational automation remain deferred.

## Target flow

1. **Elicit** — the human owner and requirements role identify stakeholder
   needs, sources `[I-n]`, actors, constraints, and boundaries without
   exposing module source.
2. **Draft** — the feature follows `requirements/TEMPLATE.md`. Requirements
   use unique IDs, binding `shall` language, observable outcomes, and
   verification methods.
3. **Skill gate** — before baseline submission, the requirements Skill checks
   structure, mandatory boundaries, IDs, citations, vocabulary, and coverage.
   Any finding means the Skill has failed: stop and return the draft to the
   author. Do not hand the baseline to CI or rewrite the requirement to clear
   the finding.
4. **Approve and verify the baseline** — a human reviews intent and approves
   the pull request. The planned `spec.yml` then checks only submission
   integrity: baseline/register agreement, baseline immutability, and presence
   of the Skill's evidence package. It does not repeat IDs, citations,
   vocabulary, or coverage checks and never rewrites requirements. The approved
   commit SHA is recorded in `requirements/README.md`. Implementation does not
   start before this point.
5. **Derive verification** — the verification Skill in `derive` mode uses a
   fresh sandbox and the approved baseline while blind to module source.
6. **Implement** — the implementation Skill uses another fresh sandbox with
   one feature, one branch, the approved baseline, its assigned module, and
   failure reports. It works test-first and never changes verification assets.
7. **Verify independently** — the verification Skill in `verify` mode uses a
   separate fresh sandbox to check the integrated change against every
   requirement and record evidence and uncovered IDs.
8. **Deliver** — required workflows run the full check chain, protected-path
   rules, contract checks, and acceptance evidence. Guarded merge or release
   additionally requires health checks and rollback when a target exists.
9. **Operate and improve** — the operations Skill uses `triage` mode for
   incidents and `learn` mode for reviewed improvement proposals. Monitoring
   and release execution remain deterministic workflow responsibilities.

## Validation responsibilities

The requirements Skill owns IDs, citations, vocabulary, and coverage before
baseline submission. Future `spec.yml` owns only baseline/register integrity
and evidence presence. A defect reaching CI is escalated as a Skill process
failure, not silently corrected or reprocessed as a new authoring stage.

## Four Skills and role isolation

| Skill and mode | Receives | Produces | Must not |
|---|---|---|---|
| Requirements | Named sources, current draft, human answers | Feature draft and baseline review package | See module source, invent facts, approve its own output |
| Implementation | Approved baseline, assigned module, failure reports | Implementation and evidence | Edit requirements or verification assets, exceed module scope |
| Verification — `derive` | Approved baseline and named contracts | Verification assets traced to requirement IDs | See module source or weaken coverage |
| Verification — `verify` | Integrated change and approved baseline | Requirement-by-requirement verdict and evidence | Edit implementation or hide uncovered IDs |
| Operations — `triage` / `learn` | Alerts, tickets, and structured reports | Incident analysis and improvement PRs | Change production or activate proposals |

Four Skills cover the target work without combining incompatible responsibilities.
Modes reduce file count, not independence: every mode starts in a fresh session,
and implementation never shares a session with verification derivation,
independent verification, triage, or learning.

Git-reviewed Markdown artefacts are the hand-off; sandboxes do not share a
filesystem or conversation history. Independent features may run in parallel
only when their files and integration order are independent.

Skill instructions and `allowed-tools` declarations are not security
boundaries. Enforcement comes from sandbox scope, protected paths, CODEOWNERS,
database roles, and required CI checks. Hooks are convenience checks only;
workflows are authoritative.

## Stop and escalation conditions

Stop and return to the human owner when:

- A requirement is ambiguous, compound, unverifiable, or missing a boundary
- Filtering findings or open questions remain unresolved
- A baseline has not been approved or has changed during downstream work
- External facts, contracts, or ownership are missing
- Work touches pricing, VAT, order totals, authentication, HMAC, migrations,
  public routes, or published events outside the assignment
- The same failure diagnosis repeats; a third attempt requires a materially
  different diagnosis or escalation
- A check cannot pass without weakening a test or crossing a boundary

## Audit and hardening

No separate hardening folder is maintained at the skeleton stage. Independent
verification and the stop rules already cover boundary leaks, contract drift,
idempotency, missing error paths, security, and unsupported claims.

Findings require evidence: file and line with a snippet, or the relevant log,
event, release, and commit. Blocking findings stay in the pull request or issue
until resolved. A dedicated audit checklist and advisory register should be
reintroduced only when repeated audits of delivered modules demonstrate the
need; premature manual audit machinery would add noise without improving the
current skeleton.

## Current skeleton and deferred work

| Area | Current state |
|---|---|
| Requirements policy | `requirements/STANDARD.md` defined |
| Feature structure | `requirements/TEMPLATE.md` defined |
| Ambiguity rules | Starter YAML defined; manual application until a linter exists |
| Feature specifications | Legacy frontend/backend files removed; new features start from `TEMPLATE.md` |
| Role guides | Four Skills defined; refinement from real usage deferred |
| `.ai/` | Only shared conventions and external-system fact guidance retained |
| Submission-integrity workflow | Not implemented; authoring checks are not duplicated |
| Hooks | Not implemented; later convenience layer only |
| Application and verification assets | Not implemented |
| Delivery and operations | Target flow only |

## Improvement rule

When the same failure repeats, propose a deterministic check or a canonical
policy change through a pull request. Record the evidence and affected
requirement IDs. Agents do not activate their own improvements, and new
automation is added only when it removes a repeated manual failure.
