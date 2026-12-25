# Composable Commerce

An experiment in building a headless B2B commerce platform as standalone
services, driven by AI agents under strict human oversight. One engineer,
small budget, sandbox only. Design phase, nothing final.

## Architecture

Stateless, standalone services. A service knows another only through its
published event and `schema.json` contract; no shared code, no shared
module. Communication is asynchronous events; drift is caught by generated
contracts and tests, not by review.

Data lives in one database instance with one schema and one DB role per
service, granted only its own schema. No cross-service tables, FKs or
queries, ever.

| Service | Responsibility | Publishes | Consumes |
|---|---|---|---|
| Catalog | Products/variants, search docs, signed prices | `ProductUpdated` | — |
| Merchant | B2B accounts, CVR + VIES validation, discounts | `MerchantApproved` | — |
| Checkout | Cart validation (MOQ, pack sizes), VAT, order creation | `SalesOrderPlaced` | — |
| SalesOrder | Order ledger, state machine | `SalesOrderInvoiced`, `SalesOrderRequiresManualAction` | `SalesOrderPlaced` |
| Accounting | Invoice sync, idempotency, manual-action handling | — | `SalesOrderPlaced` |
| Notification | Alerts for manual-action orders | — | `SalesOrderRequiresManualAction` |

The storefront is headless: static-first, selective server rendering,
HMAC-signed requests through a single gateway. Net prices never render for
anonymous visitors. Frontend types are generated from service contracts in
CI, so contract drift is a failed build.

## Agentic pipeline

Spec before code, verified twice: Gate A approves intent, Gate B accepts
behavior. Agents are stateless LLM calls in narrow roles, driven through
in-browser Work chats and cloud coding sessions (subscription-billed, no
API key), scripted into Artisan commands only once a step repeats:

```text
INSTRUCTIONS.md            human notes, business and technical, per module
  -> requirements chat     Vibe Work + .ai/prompts/requirements.md
  -> Gate A                human approval of requirements.md
  -> gherkin chat          ## Scenarios appended to requirements.md
                           (Gherkin in a fenced block; format-only, executed by nothing)
  -> tester chat           suite from the spec, blind to the code
  -> build session         coder agent (Vibe Code Web) to green:
                           lint, Pint, PHPStan, Pest, arch; coder sees failure
                            reports only, never test source
  -> Gate B                human acceptance slice; push only on ok
                           (diagnosis-based attempts, max 3 runs + 1
                           escalation when stuck)

Periodic:
  -> manual audit          whole diff + .ai/hardening/CHECKLIST.md
```

**Spec format.** Requirements follow the quality attributes of
[ISO/IEC/IEEE 29148](https://www.iso.org/obp/ui/es/#!iso:std:72089:en):
uniquely identified ([R-n]/[E-n]), traceable ([I-n] citations, coverage
checked both ways), atomic (one requirement per [R-n]), verifiable
(every rule gets a scenario) and implementation-free (spec agents never
see code). Deviations, deliberate: scenarios live inside requirements.md as a
## Scenarios section (one spec artifact per module), reviewed in two
small gates — rules first, then the appended section — instead of
one big approval; and Gherkin is format-only, read by humans and AI,
executed by nothing. The project's own addition to the practice: modal
verbs (shall, should, may, might, could) sit on the vague-word blacklist
with "appropriate" and "as needed" — a rule is a present-tense
statement ("the listing shows"), because "the system shall" leaves the
behavior to the reader, and an AI reader fills gaps with guesses.

Spec agents never see code; the coder sees one module folder, contracts
and failure reports only; the Tester derives the suite from the approved
spec, blind to the implementation, and never writes implementation
code; every LLM output is verified by a script or by a human. The same
failure twice earns a check: conventions grow only from repeated real
failures. Scripts earn their place the same way: an ai:* command exists
only after the manual step it wraps has repeated.

## Folder structure

```text
composable-commerce/
├── AGENTS.md                        # house rules, agents read this first
├── docs/
│   ├── Architecture.md              # services, events, data, testing
│   └── Pipeline.md                  # agentic pipeline and rationale
├── .ai/
│   ├── conventions.md              # hard rules for all agents
│   ├── prompts/                     # one prompt per agent role
│   ├── vendors/                     # external API facts, the only API source
│   └── hardening/
│       ├── CHECKLIST.md             # manual audit + escalation reference
│       └── OPEN.md                  # unresolved advisory findings
├── docker-compose.yml               # planned: ephemeral dev database (postgres)
├── database/
│   └── bootstrap.sql                # planned: per-service schemas and roles as code
├── tests/                           # planned: Tester-owned suite (protected)
├── .github/                        # planned (first build session)
│   └── PULL_REQUEST_TEMPLATE.md     # proof form
├── apps/                            # planned (first build session)
│   ├── api/                         # Laravel application
│   │   ├── app/Console/Commands/    # make:module; ai:* when earned
│   │   ├── config/ai.php            # roles, models, budgets
│   │   ├── routes/api.php           # /api/health only
│   │   └── modules/
│   │       └── <Module>/
│   │           ├── INSTRUCTIONS.md  # business + technical notes (human)
│   │           ├── MODULE.md        # card, facts generated by ai:deliver
│   │           ├── schema.json      # published event/query contracts
│   │           ├── <Module>ServiceProvider.php
│   │           ├── requirements.md  # approved by Gate A
│   │           ├── Actions/ Events/ Listeners/ Models/ Migrations/
│   │           ├── routes.php
│   │           └── Tests/
│   └── web/                         # headless storefront
│       └── src/types/              # generated from schema.json in CI
└── .githooks/                       # planned (first build session)
```

## Status

Early. Design phase, no service delivered yet.
