# Agentic pipeline

Built for one engineer on a small budget. You give instructions; agents turn them into a delivered module. Orchestration is deterministic (Artisan commands), agents are stateless calls, and nothing carries over between runs except files in the repo.

## Flow

One engineer, two blocking gates per module: Gate A approves intent, Gate B accepts delivered behavior. Everything else is a script, a skim or a batch.

```text
modules/<Module>/INSTRUCTIONS.md                         <- you
  -> php artisan ai:requirements <Module> --chat    you + Requirements agent -> requirements.md
  -> php artisan ai:approve <Module> requirements   -- Gate A (you; the intent gate)
  -> php artisan ai:gherkin <Module>                Gherkin agent appends ## Scenarios to requirements.md; scripts check it
  -> php artisan ai:approve <Module> gherkin        skim the appended @E section
  -> Tester chat                                 Pest suite derived from the approved spec,
                                                    blind to the build session
  -> php artisan ai:build <Module>                  Coder (Vibe Code Web) until lint, PHPStan, Pest, arch, Infection pass against the Tester's failure reports;
                                                   every new event has an outbox write, every listener a dedup check.
                                                   A module touching the event bus runs the queue-driver suite once.
                                                   Attempts sharing a diagnosis count once; a third run needs a
                                                   new diagnosis, else escalation. Max per module: three Coder
                                                   runs + one escalation session.
  -> php artisan ai:deliver <Module>                card facts checked, SYSTEM_MAP.md regenerated, spend logged; prepares the commit
  Gate B (you): acceptance slice                     two or three golden scenarios against the delivered
                                                   behavior; push only on your ok
Periodic (every 3-4 delivered modules):
  -> manual audit (you)                             whole diff since the last audit, worked through
                                                   .ai/hardening/CHECKLIST.md
  -> php artisan ai:build <Module> --findings=<report>   fix rounds for blocking findings
```

Approval is a commit of the artefact. A command refuses to run if the previous artefact changed after approval. `ai:deliver` refuses to run while anything is red or the card doesn't match the code. Audits never block delivery.

Failures become pipeline improvements by one convention line in `.ai/conventions.md`: when the same failure shows up twice (audits and escalations are the record), add a check or a convention line. No learning agent, no lesson files.

## Minimal mode: manual first

The flow above is the destination, not the starting point. Until a manual
step repeats, you drive it by hand. The roles and their prompts stay the
same:

- Requirements and Gherkin: a chat with .ai/prompts/<role>.md pasted in
  plus the inputs the prompt names. Same output, no PHP around it.
- Tester: a chat with .ai/prompts/tester.md deriving the Pest suite
  from the approved spec, blind to the build session. Failure reports
  are pasted into the Coder session; code never goes the other way.
- Coder: a Vibe Code Web session (browser, cloud sandbox) with AGENTS.md
  and .ai/prompts/coder.md as instructions, working from the spec and
  failure reports only. No coding harness is installed or invoked in
  this mode; the cloud sandbox is the runtime.
- You are the scripts: citation, coverage and vocabulary checks are your
  read of the draft. The gates and the slice never change.
- Automated from day one (the whole protection layer at this scale): pest
  arch tests on module folders, a scenario-coverage check ([R-n] and
  @E-n both ways), one CI workflow running the chain.
- Deferred until earned: ai:* commands, spend.csv, SYSTEM_MAP.md
  generation, MODULE fact diffs, harness worktrees. Reliability stays
  proportional to consumers: the outbox write exists from the first
  event; idempotency listeners and the replay/kill test arrive with the
  first consumer.
- In-browser and subscription-billed, end to end: Work chats for
  Requirements and Gherkin, Vibe Code Web sessions for building. No API
  key, no local installs, no pay-per-token spend. The Mistral API key
  belongs to scripted mode only and is created together with the first
  ai:* command that earns automation.

Earn rule: automate the step you catch yourself repeating, or the check
you skipped once out of tiredness. Everything else keeps a human driver.

## Your time

| Step | What you do | Time |
|---|---|---|
| `INSTRUCTIONS.md` | Write business lines and technical notes | 10 min |
| Requirements chat | Answer the agent's edge-case questions | 30–60 min |
| Gate A | Approve | 2 min |
| Gherkin | Skim the `@E` scenarios | 5 min |
| Escalation session | Drive the verdict in Vibe Code | Rare |
| Gate B | Run the acceptance slice | 5 min |
| Periodic audit | Work the checklist, triage into fix rounds and `OPEN.md` | ~30 min per run |

## Agents

| Agent | Input (all it gets) | Output | Must NOT |
|---|---|---|---|
| Requirements | `conventions.md`, `INSTRUCTIONS.md` (Business + External systems), `SYSTEM_MAP.md`, cards of modules it names, current draft + your last answer | `requirements.md` | mention code or frameworks; invent rules or integrations; finish with open questions |
| Gherkin | `conventions.md`, approved `requirements.md`, dependency cards | `## Scenarios` section of `requirements.md` (Gherkin) | add scope; skip an `[R-n]` or `[E-n]`; assert implementation detail |
| Coder | `conventions.md`, requirements (rules and scenarios), `INSTRUCTIONS.md` (Technical notes), dependency cards + schemas, `.ai/vendors/*` it needs, Tester failure reports, the module folder | code, migrations, `MODULE.md` notes | edit `requirements.md`, tests (Tester-owned), `composer.json` or other modules; open test source |
| Tester | `conventions.md`, approved `requirements.md` (rules + scenarios), `INSTRUCTIONS.md` (Technical notes), dependency cards + schemas, `.ai/vendors/*` in scope | test suite (Pest) + failure reports | see the implementation; write implementation code; weaken, skip or delete a test; negotiate spec meaning |

Audit and escalation are human work: you with `.ai/hardening/CHECKLIST.md`, in a Vibe Code session when interactive.

Enforcement, in order of cheapness: the Coder runs on a DB role granted only its module's schema, so a cross-service query fails at the database. In browser mode the "must not" list is enforced by the prompt, arch tests and the required CI checks; a local CLI harness (e.g. Pi's protected paths) can add filesystem-level protection when running scripted from a machine. Arch tests and card diffs catch the rest in `ai:deliver`.

## Requirements: discussion first

The expensive thinking happens here, with you. In `--chat` mode the agent challenges each rule against a fixed edge-case checklist (see `.ai/prompts/requirements.md`) and asks only what applies. Every answer becomes a rule `[R-n]`, an edge case `[E-n]` with an exact outcome, or an out-of-scope line.

Each turn sends `INSTRUCTIONS.md`, the current draft and your last answer, never the full transcript, so a long discussion costs the same per turn as a short one.

Gate A script: *Open questions* is empty, every `[R-n]` cites an `[I-n]`, every `[E-n]` cites an `[R-n]` and states its outcome with exact status and event names.

The zero-cost option is the default: hold the discussion in a Work chat you already pay for, using the same prompt, and paste the result into `requirements.md` (the discussion input is `INSTRUCTIONS.md` + draft + your last answer, so it fits one message). `ai:requirements <Module> --validate` runs the checks only.

## Feature requirements

Feature-level requirements live in `requirements/`: one file per surface
the feature touches (`frontend/<feature>.md`, `backend/<feature>.md`),
indexed with the feature table and shared conventions in
`requirements/README.md`. PLP and PDP set the convention; every new
feature (cart, checkout, order confirmation, ...) follows it:

- One file per surface. The second surface cross-references; requirements
  are never duplicated across the two.
- Shared contracts (`product-schema/`) are linked, never restated.
- Capabilities are named by role, not by vendor ("the search service");
  a replacement engine must satisfy the same text unchanged.
- Grounded in cited research where it exists (UX sources for the
  storefront, API docs for integrations); sources linked in the file.
- Every file lists open questions and is a draft until approved at
  Gate A. Nothing is implemented before approval.
- Approved feature requirements are the source material for the
  `INSTRUCTIONS.md` files that enter the build flow above.

## Gherkin: derived, not designed

One `Rule:` per `[R-n]`, at least one happy-path scenario per rule, and one scenario per `[E-n]`, tagged `@E-n`. Scripts check coverage both ways. The format is Gherkin, kept for its baked-in examples: Given/When/Then makes a scenario readable without training. The section is human-approved, read by the Tester and the Coder, and executed by nothing — an approved contract, never a parser target. (Gherkin 2008, EARS 2009: the age was never the issue; what executes the words is.)

Format guardrails, script-checkable: spec files are policed by the
conventions.md word list, so "appropriate", "as needed" or "should" is a failed
check and ambiguity surfaces at your skim, not inside the build. Specs
stay declarative: a spec file states facts and never carries
instructions to an agent, which also makes it a dead end for prompt
injection from LLM-drafted requirements.

Execution belongs to the Tester role: a separate session derives the Pest suite from the approved spec, blind to the implementation, speaking in events, statuses, HTTP responses and stored state. The Tester may only add tests; weakening one is a stop-and-report. The Coder never opens test source: it works from failure reports (scenario id, expected vs observed, trimmed output). No agent grades its own work, no suite can be bent to fit the code, and the chain, not an agent, is the grader. Enforcement honesty: in a shared repo the blindness is prompt-enforced and audit-checked; the scripted mode's separate worktree is the upgrade if special-casing ever shows up.

## Gate B: the acceptance slice

Green tests prove the module matches its spec; they cannot prove the spec matches your intent. Before the commit is pushed, run two or three golden scenarios against the delivered behavior: one authenticated request, one money path, one event consequence. Five minutes, your own hands (curl through the gateway or a watched suite rerun). Surprises go back as fix-spec or fix-code decisions. No slice, no push.

## Audit and escalation (manual)

No Hardening agent: the codebase will be one to six modules deep for a long time, and the audit is worth a human's judgment precisely there. You are the whole-system reviewer.

**Audit**, every 3–4 delivered modules: read the entire diff since the last audit and work through `.ai/hardening/CHECKLIST.md` (boundary leaks, event drift, outbox gaps, idempotency, missing error paths, security, cards overstating the code, `OPEN.md` regressions). Blocking findings become fix rounds (`ai:build <Module> --findings=<report>`); advisory findings go to `OPEN.md`. Evidence rule: a finding only counts when you can quote file + line + snippet; you are the quote-check.

**Escalation**, when a module exhausts its three runs (or a check cannot pass without breaking a boundary): a Vibe Code session you drive. Input: failing scenario, trimmed output of all attempts, module diff. One verdict:

| Verdict | Meaning | Next step |
|---|---|---|
| `fix-code` | Implementation wrong; diagnosis names cause and files | One extra Coder round with the diagnosis |
| `fix-contract` | A dependency's schema or card doesn't match reality | Stops; you decide |
| `fix-spec` | Requirements or Gherkin contradict or are untestable | Stops; back to Gate A |

One escalation per module: at most three Coder runs + one escalation session. Evidence thin: prefer fix-code with stated uncertainty over inventing a contract or spec problem.

Automation trigger, revisited at the first audit that finds itself repeating the previous one, or beyond ~6 delivered modules: turn CHECKLIST.md into a Hardening agent prompt (the evidence rules already fit an agent).

`.ai/hardening/OPEN.md` is the audit's only memory: unresolved advisory findings, capped at ~30 lines. Nothing else reads it.

## Self-healing (theoretical mode, off by default)

Documentation only until a heal-class failure has actually repeated,
the earn rule applies. Nothing below is built.

```text
trigger: failed "chain" run, or a cron watchdog
  1. Reproduce: rerun the chain, capture the first red, trimmed
  2. Classify (one scripted API call, the healer prompt; this is the
     path where the Mistral API key earns existence):
     flake | env-drift | code-bug | contract
  3. flake -> rerun x3; still flaky: quarantine, line in OPEN.md, report
  4. env-drift -> patch the drifted artifact; chain + Infection >=
     baseline; card facts regenerated
  5. code-bug / contract -> never auto-patched; issue + report; the
     normal build flow (or Gate A) handles it
  6. green patch -> PR "heal: <class> (<check>)"; required chain runs
  7. merge per the ladder below
  8. HEALS.md log: class, check, diff size, tokens; > K per week ->
     healing switches itself off, human looks
```

Autonomy ladder:

- **L1:** healer opens the PR, chain green, you merge. Gate B shrinks to
  reading a diff.
- **L2 (the theoretical step):** the bot auto-merges, only when all of:
  diff within the allowlist (lockfiles, config defaults, test
  quarantine), ~50 lines max, Infection not worse, card facts match,
  class is flake or env-drift. Anything else falls back to L1. Merged to
  main is "launched" in this phase; a real launch step appears only if
  a staging environment ever exists.
- **L3 (auto-heal anything): rejected.** The stops list (pricing, VAT,
  auth, events, contracts) is inherited verbatim by the healer; those
  classes never auto-merge.

What it bends, stated rather than hidden: L2 contradicts "you don't push
what you haven't seen work", the human Gate B, and branch protection as
law (the bot needs a bypass). The design answer is an explicit exception
clause: the patch class gets scriptified acceptance (chain + scope +
mutation checks stand in for your eyes); everything outside it keeps the
human gates. Whether scripts can substitute human acceptance for that
narrow class is itself an experiment arm. In a dev-only project with no
users, nothing breaks on its own, which is exactly why this stays
theoretical.

## Module cards

`MODULE.md` is how the next module learns about this one. `ai:deliver` generates the facts and the Coder writes only *Purpose* and *Integration notes*:

| Section | Source |
|---|---|
| Depends on | Coder, enforced by a generated arch test |
| Consumes / Publishes | Scan of listener type-hints and `event(...)` calls |
| HTTP routes | `php artisan route:list --name=<slug>. --json` |
| Tables | Module migrations |
| Config/env | `config()` / `env()` keys used in the module |

A mismatch between the card and the generated facts blocks delivery. `SYSTEM_MAP.md` concatenates all cards with the commit hash and is never edited by hand. Agents for the next module load `SYSTEM_MAP.md` plus only the cards and schemas of modules they depend on.

Every published contract (`schema.json`) carries a `version` field. The storefront pins it when generating types, so contract drift is a failed frontend build, not a runtime surprise.

## Hallucination controls

Every LLM output gets verified by a script or by you.

| Stage | Risk | Check |
|---|---|---|
| Requirements | Invented rules | Each rule cites `[I-n]` from `INSTRUCTIONS.md`; one requirement per `[R-n]`; a script rejects missing or unknown citations, conjunctions in a rule, and modal verbs. Each `[E-n]` cites an `[R-n]` and states its outcome. Gate A requires empty *Open questions*. |
| Gherkin | Missing or extra scenarios | Each `Rule:` carries `[R-n]`, each edge-case scenario `@E-n`; a script checks coverage both ways and rejects the conventions.md vague-word list in spec files. You skim. |
| External APIs | Invented endpoints/fields | `.ai/vendors/<system>.md` is the only API source; `Http::preventStrayRequests()`; sandbox run before delivery. |
| Code | Non-existent classes or packages | PHPStan level 8, arch tests; `composer.json` protected. |
| Tests | Tests that can't fail | Tester derives the suite blind to the implementation, from the approved spec only; `Http::fake()` only for external systems; Infection on the module; the Coder never sees test source. |
| `MODULE.md` | Card lies | Facts generated and diffed. |
| Manual audit | False findings | Every finding quotes file + line + snippet, verified against the file before being recorded; drop anything you can't quote. |
| Missed events | Silent event loss | Outbox row required in the same transaction; a script red-flags a state change that should have published but has no outbox row. |
| Double application | Duplicate delivery | Every listener asserts the dedup check exists; the queue-driver suite kills a consumer mid-handler and asserts redelivery with no double effect. |

Low temperature (0–0.2) for Requirements, Gherkin and Tester. "I don't know" is a valid answer; answer the questions instead of re-running the agent.

## Token budget

Ordered by how much they save.

- **You think, agents transcribe.** Edge cases get settled in the requirements discussion; Gherkin and code follow mechanically, with fewer failed attempts. The discussion runs in a chat you already pay for, so it costs no API tokens at all.
- **Draft, not transcript.** Each chat turn sends the current draft and your last answer, never the history.
- **The spec is the contract; the Tester owns its execution.** The Tester derives the suite blind to the code; the Coder sees failure reports only; the chain is the grader.
- **Cheapest check first.** The Coder loop runs `php -l`, Pint, PHPStan, Pest, Infection in that order and returns only the first failing check, trimmed to the failing item and the first stack trace.
- **Boilerplate by generators.** `make:module` and the `make:module:*` commands, TypeScript types from `schema.json`; agents only fill in logic.
- **Small Coder context.** The module folder, the dependency cards and schemas it needs, and nothing else up front; the session reads further files on demand.
- **Stable prefix first.** Guardrail + conventions + template, then the task, so the provider cache stays warm. Keep one model per role so the cache stays warm.
- **Batched whole-system review.** One manual audit per 3–4 modules instead of one review each; escalation at most once per module.
- **Hard caps.** `max_tokens` per role, three attempts + one escalation session, a token budget per module (`ai.module_budget_tokens`) after which `ai:build` stops, and prepaid credit without auto top-up.
- **Measure, when scripted.** `ai:deliver` sums the JSON usage of agent responses into `.ai/spend.csv` per module and role; until then the prepaid cap is the budget.
- **Deterministic where possible.** Approval, card facts, `SYSTEM_MAP.md`, citations, coverage and budgets are scripts.

## Models and harness

Default access is the browser: Work chats and Vibe Code Web sessions run
on the Vibe subscription, nothing to install, no credentials to manage.
Everything below describes the scripted path, the only place the API
key, `config/ai.php` and the prepaid cap exist. They are created
together, when the first ai:* command earns automation, never before.

Moving off the browser, reference for the day the CLI or desktop app
earns its place:

- API key: create at console.mistral.ai (activate the platform, generate
  a key: https://docs.mistral.ai/getting-started/quickstarts/studio/activate-and-generate-api-key),
  `export MISTRAL_API_KEY=...`. Billing switches from the subscription
  to pay-per-token: set the prepaid cap first, no auto top-up.
- `config/ai.php` below becomes live: base_url + roles per the table.
- Local coding: the Vibe CLI or the desktop app for Code
  (https://docs.mistral.ai/getting-started/quickstarts/vibe-code/install-cli);
  worktrees per run once spawns are scripted (Pi).

One provider: Mistral, via `api.mistral.ai/v1` (OpenAI-compatible). La Plateforme's catalog includes third-party families, so roles stay on different model families without a second vendor. Model IDs live only in `config/ai.php`: a retirement or price change is a one-line diff found by the audit, never an incident.

| Role | Model | Why |
|---|---|---|
| Requirements | `mistral-5-flash` | Low volume, hybrid reasoning; escalate to `mistral-large-4` for tangled domains |
| Gherkin | `mistral-5-nano` | Mechanical derivation, cheapest per call |
| Tester | `mistral-5-flash` | Suite derivation and gap probing; different family from the Coder |
| Coder | `deepseek-v4.1-flash-1017` | Highest volume, cheapest, built for agentic coding, 1M context |
| Coder escalation | `mistral-large-4` | The rare hard run: most capable agentic-coding model, wrong price for volume |

Exact slugs are verified once, at the spike, via `GET /v1/models`; the
5-series is preview-grade on the chat side, so pin GA models for
Requirements if the API flags them preview. Gherkin tolerates preview
models: its output is fully checked by scripts anyway. Model IDs live
only in this config.

`apps/api/config/ai.php`:

```php
return [
    'base_url' => env('AI_BASE_URL', 'https://api.mistral.ai/v1'),
    'api_key' => env('MISTRAL_API_KEY'),
    'module_budget_tokens' => 400_000,   // ai:build stops when a module has spent this
    'roles' => [
        'requirements' => ['model' => 'mistral-5-flash', 'max_tokens' => 4000, 'temperature' => 0.1],
        'gherkin'      => ['model' => 'mistral-5-nano', 'max_tokens' => 3000, 'temperature' => 0.1],
        'tester'       => ['model' => 'mistral-5-flash', 'max_tokens' => 4000, 'temperature' => 0.1],
        // coder model lives in the harness config (CLI mode); escalate to mistral-large-4
    ],
];
```

Text agents are one HTTP call:

```php
$role = config("ai.roles.{$name}");

$text = Http::withToken(config('ai.api_key'))
    ->baseUrl(config('ai.base_url'))
    ->timeout(120)
    ->post('/chat/completions', [
        'model' => $role['model'],
        'max_tokens' => $role['max_tokens'],
        'temperature' => $role['temperature'],
        'messages' => [
            ['role' => 'system', 'content' => $conventions.$prompt],
            ['role' => 'user', 'content' => $task],
        ],
    ])->throw()->json('choices.0.message.content');
```

In the browser, the Coder is a Vibe Code Web session driven by the same prompt. Scripted from a local machine, the same run can go through a CLI harness such as Pi, one git worktree per run:

```php
Process::path($worktree)->timeout(1800)->run([
    'pi', '-p', $prompt, '--mode', 'json',   // provider/model flags per Pi docs
])->throw();
```

Pi is one example of such a harness: a tool loop (read, edit, run, iterate), scriptable JSON output that doubles as an audit log, path protection for the "must not" list. The contract is `process -> JSON -> worktree`, so any OpenAI-compatible harness can fill the slot. Browser sessions never install or invoke these tools; they are an option only for the scripted, local-machine path. Manual work (audit, escalation, and in minimal mode the Coder too) runs in Vibe Code sessions, which share the same account, outside the automated chain.

## Getting started

1. Skeleton in a browser coding session (`docs/Setup.md`), AI-driven like everything else: Laravel app, `make:module`, `.githooks`, `docker-compose.yml` + `database/bootstrap.sql` (schemas and roles as code, never hand-created), pest arch tests, a scenario-coverage check, one CI workflow running the chain.
2. Review `.ai/conventions.md` and the role prompts (requirements, gherkin, tester, coder; healer is theoretical).
3. Run `Catalog` through Minimal mode end to end: INSTRUCTIONS.md -> requirements chat -> Gate A -> Gherkin chat -> Tester chat -> build session -> Gate B slice -> commit.
4. Then `Merchant`, `Checkout`, `SalesOrder`, `Accounting`, same way.
5. Automate what repeated in steps 3-4: the chats become `ai:requirements` and `ai:gherkin`, the session spawn becomes `ai:build` (CLI harness), fact collection becomes `ai:deliver`. The full flow above is what this grows into.

## Design rationale

**Verification before code, and again after.** You own the oracle twice: Gate A pins intent (approved requirements and edge cases), Gate B accepts behavior (the slice). No agent writes or grades its own tests, so the Coder can't pass by bending them, and no module ships without a human watching it work.

**Borrowed from Compound Engineering** (Every): the plan is the primary artefact, and every failure should make the next build easier. **Not borrowed:** self-fixing implementers and parallel post-hoc reviewers; here verification is locked before implementation, and improvement is one convention line: the same failure twice earns a check.

**Accepted risks:**
- **You are the bottleneck.** The pipeline can't outrun the requirements discussion or the acceptance slice; two deliberately blocking gates out of a ten-step flow is the budget for that, not a cure.
- **Machinery costs before it pays.** Minimal mode is the default: every automation is earned by a repeated manual step or a skipped check; the audit stays manual until it demonstrably repeats itself.
- **One provider.** Model availability is one vendor's catalog, and vendors retire models. Mitigated by model-per-role config lines and the audit's spend/model trend check.
- **One deployment unit.** The pipeline assumes the single Laravel app; extracting a service invalidates some per-module conventions and needs a pipeline decision, not just a deploy change.
- **Testable isn't everything.** UX quality, performance and search relevance sit outside the suite; Gate B is the only behavioral check, five minutes of it.
