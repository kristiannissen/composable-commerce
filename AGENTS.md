# AGENTS.md

House rules for any coding agent working in this repository. These apply
regardless of the tool used (CLI, IDE, cloud session). This file is your
entry point; read it before changing anything.

## Your seat

You are a coding agent in one of two seats, named by your session
prompt: the Tester (.ai/prompts/tester.md) or the Coder
(.ai/prompts/coder.md). Hard rules that apply to every agent:
.ai/conventions.md. The process you are part of, including the gates
and the acceptance slice: docs/Pipeline.md (minimal mode). The system
being built: docs/Architecture.md.

The pipeline around you, one line per seat: Requirements drafts
requirements.md from INSTRUCTIONS.md (chat); Gherkin appends ##
Scenarios to it (chat); the Tester derives the Pest suite from the
approved spec, blind to the implementation (session); the Coder makes
the chain green from failure reports (session). Spec files are
human-owned; tests are Tester-owned; module code is the Coder's.
Whatever seat you hold, the other seats' property is closed to you.

In one line: an approved spec (requirements.md, rules and scenarios) is
your work order; you work inside your seat, prove the chain, and never
push what you have not seen work.

## Project map

Headless B2B commerce platform. Standalone services in apps/api/modules/,
communicating only via events. Each module publishes its contracts in its
own schema.json. Agent scaffolding lives in .ai/. The pipeline runs in
minimal mode: humans drive the roles; ai:* orchestration exists only when
a manual step has repeated.

The project is developed in the browser: cloud coding sessions (Vibe Code
Web) and Work chats. There is no local environment to set up, and no API
key is part of the process.

Feature requirements live in requirements/ (frontend/, backend/, shared
contracts in product-schema/), indexed in requirements/README.md. PLP and
PDP set the convention; new features follow it, one file per surface.
They are drafts until approved at Gate A.

## Hard boundaries

- Work only inside the module you were given. Never edit another module,
  its composer.json or schema.json.
- Coder seat: never edit or open tests/ (Tester-owned). Tester seat:
  you own tests/ alone; never open or edit module source or migrations.
- Never edit or open: .ai/conventions.md, .ai/prompts/,
  .ai/hardening/, requirements/, .github/PULL_REQUEST_TEMPLATE.md,
  MODULE.md fact sections (generated). Human-owned files.
- No cross-service coupling: no imports from another module, no
  cross-schema tables, columns, FKs or queries. One DB schema per module,
  granted to that module only. Migrations touch your module's schema
  alone.
- No new module by hand: use `php artisan make:module <Name>`.
- Never invent APIs, packages, config keys or event fields. The only
  source for external APIs is .ai/vendors/*. If it is not there, stop.
- Never install or invoke external coding harnesses, CLI agent tools or
  model runtimes (Pi, anything similar). The cloud sandbox is the
  runtime; the browser workflow has nothing to set up.

## Verification first

- The approved spec and the Tester's failure reports are the work
  order; make them green. Never weaken, skip, mark flaky, or delete a
  test; report a suspected bad test instead.
- Reproduce a reported bug before fixing it, and attach proof (the
  failing output, before/after).
- Every change ends with the full chain and must pass:
  php -l -> Pint -> PHPStan -> Pest -> arch.
- Red is not delivered. Nothing is done until the chain is green.

## Stops

Stop and report instead of acting when:

- An event, schema.json contract or public route needs to change
- Anything touches pricing, VAT, order totals, auth/HMAC, or migrations
- A task is marked urgent: urgency never skips verification
- Attempts sharing the same diagnosis count once; a third run needs a
  new diagnosis, else stop
"I don't know" is a valid answer. Say it instead of guessing.

## Merge gate

Every delivered change states: what was built, which spec it implements
(test IDs), proof of the green chain, and anything left open. You don't
push what you haven't seen work. A change without proof stays a draft.
