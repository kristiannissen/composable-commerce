# Delivery pipeline

## Purpose and current status

The target is specification-driven delivery informed by ISO/IEC/IEEE 29148.
The human owner participates in requirements elicitation and baseline
approval and handles escalations. Downstream work is intended to be
automated through narrow roles, fresh sandboxes, and deterministic gates.

The current pass builds documentation and rules only. It does not execute
this pipeline. Existing `.ai/prompts/` files are unchanged and are not the
canonical instructions for new requirements. Skills, the linter, hooks,
workflows, application code, and operational automation remain deferred.

## Target flow

1. **Elicit** — the human owner and requirements role identify stakeholder
   needs, sources `[I-n]`, actors, constraints, and boundaries without
   exposing module source.
2. **Draft** — the feature follows `requirements/TEMPLATE.md`. Requirements
   use unique IDs, binding `shall` language, observable outcomes, and
   verification methods.
3. **Validate** — structure, mandatory boundaries, ambiguity rules,
   citations, and two-way traceability are checked. Errors block progress;
   review findings require explicit resolution. Automation never rewrites a
   requirement to clear a finding.
4. **Approve the baseline** — a human reviews and approves a pull request.
   The approved commit SHA is recorded in `requirements/README.md`.
   Implementation does not start before this point.
5. **Derive verification** — an independent role in a fresh sandbox derives
   verification assets from the approved baseline while blind to the
   implementation.
6. **Implement** — a fresh coding sandbox receives one feature, one branch,
   the approved baseline, its assigned module, and failure reports. It works
   test-first and never changes verification assets to obtain green.
7. **Verify independently** — another fresh sandbox checks the integrated
   change against every requirement and records evidence and uncovered IDs.
8. **Deliver** — required workflows run the full check chain, protected-path
   rules, contract checks, and acceptance evidence. Guarded merge or release
   additionally requires health checks and rollback when a target exists.
9. **Operate and improve** — monitoring and triage produce structured
   reports. Learning proposals change policy, requirements, tests, or Skills
   only through reviewed pull requests.

## Roles and isolation

| Role | Receives | Produces | Must not |
|---|---|---|---|
| Requirements | Named sources, current draft, human answers | Feature draft and open questions | See module source, invent facts, approve its own output |
| Verification derivation | Approved baseline and named contracts | Verification assets traced to requirement IDs | See implementation or weaken coverage |
| Coder | Approved baseline, assigned module, failure reports | Implementation and evidence | Edit requirements or verification assets, exceed module scope |
| Independent verifier | Integrated change and approved baseline | Requirement-by-requirement verdict and evidence | Grade from implementation assumptions or hide uncovered IDs |
| Triage and learning | Structured operational and verification reports | Incident analysis and improvement PRs | Activate changes directly |

Each implementation or verification task uses a fresh sandbox and branch.
Git-reviewed Markdown artefacts are the hand-off; sandboxes do not share a
filesystem or conversation history. Independent features may run in parallel
only when their files and integration order are independent.

Skill instructions are not a security boundary. Enforcement comes from
sandbox scope, protected paths, CODEOWNERS, database roles, and required CI
checks. Hooks are convenience checks only; workflows are authoritative.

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

## Current skeleton and deferred work

| Area | Current state |
|---|---|
| Requirements policy | `requirements/STANDARD.md` defined |
| Feature structure | `requirements/TEMPLATE.md` defined |
| Ambiguity rules | Starter YAML defined; manual application until a linter exists |
| Existing feature specifications | Retained unchanged as legacy reference material |
| Role prompts and Skills | Unchanged; migration deferred |
| Linter and specification workflow | Not implemented |
| Hooks | Not implemented; later convenience layer only |
| Application and verification assets | Not implemented |
| Delivery and operations | Target flow only |

## Improvement rule

When the same failure repeats, propose a deterministic check or a canonical
policy change through a pull request. Record the evidence and affected
requirement IDs. Agents do not activate their own improvements, and new
automation is added only when it removes a repeated manual failure.
