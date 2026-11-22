# Atlas NetCare — Agent Contract

> **Read `docs/INDEX.md` before doing anything substantial.** This file is the summary; the docs folder is the source of truth. If this file and `docs/` disagree, `docs/` wins and this file needs updating.

---

## What this project is

**Atlas NetCare** is a campus network monitoring and IT operations portal. It started as a university capstone project and is now a solo project, being upgraded to 2.0.

It serves three roles (Student IT Assistants, Network Engineers and System Administrators) across four operational areas plus one analytics area:

1. Wi-Fi access point telemetry and a live Network Monitor
2. Digital lab-PC maintenance checklists
3. Workspace incident ticketing
4. Automated duty rosters and shift alarms
5. Predictive maintenance risk scoring

## Current status

| | |
|---|---|
| **Version** | 1.0 is complete: seven modules, every functional requirement with code and at least one test. The test count lives in `docs/progress/build-log.md` and `11-installation-guide.md`, nowhere else. |
| **Now** | Building 2.0, which watches a real network instead of a simulated one. **Read `docs/roadmap.md` before starting work.** It lists the phases, the task in progress and the ADRs (0010 to 0014) behind them. |
| **Last updated** | 2026-10-27 |

## Stack

Pinned versions, verified in the installed lock file. Do not upgrade any of these without an ADR.

| | Version | Notes |
|---|---|---|
| **Laravel** | 12.70.1 | Pinned to 12 (ADR-0008). Laravel 13 needs PHP 8.3, and the suite still runs on PHP 8.2. |
| **PHP** | 8.3 in the image, 8.2.12 on the host | The image runs FrankenPHP 1.13.2 on PHP 8.3. The test suite runs on XAMPP's PHP 8.2 and on 8.2 in CI, so code must run on 8.2. |
| **Breeze** | 2.4.2 | Blade stack. Registration deliberately removed. |
| **Blade** | — | Server-side templating. All 31 shared components live in `resources/views/components/` — see them at `/dev/gallery`. |
| **Tailwind CSS** | 3.4.19 | Configured in `tailwind.config.js`, **not** the CSS-based v4 config |
| **Alpine.js** | 3.16 | Dropdowns, modals, the mobile drawer, the poll timer. No plugins installed. |
| **Chart.js** | via `window.Chart` | Wired in `resources/js/app.js` with shared defaults |
| **Database** | PostgreSQL 16 + TimescaleDB 2.31.0 | `DB_CONNECTION=pgsql`, the `db` service in `compose.yaml` (ADR-0011). What differs from MariaDB, which Atlas ran on until 2026-10-22, is in `docs/04-database.md`. |
| **Runtime** | Docker Compose | `app`, `worker` and `scheduler` from one image, plus `db` (ADR-0012) and `backup`, which `.env.example` turns on. The app container caches its config, so **never run the tests inside it**: they would wipe the real database. |
| **Node** | 24 | Builds the front end, and runs the browser tests. |
| **Playwright** | 1.64.1 | Browser tests only, in `tests/Browser/` (ADR-0015). |

No React, no Vue, no Livewire, no Inertia. If a task seems to need one of those, it does not — raise it as an open question instead.


---

## Where to find things

| If you are about to… | Read first |
|---|---|
| Do anything at all | `docs/INDEX.md` |
| Write a migration or model | `docs/04-database.md` |
| Add a controller, route, or service | `docs/03-architecture.md` |
| Touch anything to do with mock/fake/seeded data | `docs/05-data-strategy.md` |
| Build a screen or Blade component | `docs/06-ui-conventions.md`, then look at `/dev/gallery` — the component probably already exists |
| Give something a status colour | `app/Support/Tone.php` — one method per surface, and nowhere else |
| Work on one specific feature area | `docs/modules/` for its spec. Progress tracker: `docs/progress/build-log.md` |
| Understand *why* something is built this way | `docs/decisions/` |
| Check whether a requirement exists | `docs/01-requirements.md` |
| Know what is still undecided | `docs/02-open-questions.md` |
| Use a domain word correctly | `docs/glossary.md` |

---

## Hard rules

These are not stylistic preferences. Each one is here because breaking it has already cost this project time.

1. **No business logic in controllers.** Anything that decides, computes or changes state goes in `app/Services/`: state machines, scoring, SLA arithmetic, aggregation for a report. A controller validates via a Form Request, calls the service, and returns a view or JSON. **Assembling a filtered list for one screen is not business logic** and may stay in the action — roughly twenty `index` methods build a query from request filters, and moving those to services would buy nothing. The test is whether a second caller would need the same answer: if yes, it is a service. The same test lets a plain admin create or edit, where validation and the role or policy check are the whole rule, write the model from the controller. `ReportController` failed that test at 309 lines and became `ReportingService` on 2026-09-04.
2. **No database queries in Blade.** Views receive data as props. They never call `::all()`, `::where()`, or a relationship that triggers a query.
3. **No magic numbers.** Every threshold, weight, SLA hour, and interval lives in `config/atlas.php`. If you are about to type a number that represents a business rule, put it in config instead.
4. **One migration per table, never edited after merge.** Schema changes go in a *new* migration. Editing a merged migration silently breaks every database that already ran it.
5. **Small commits on a branch, each one green.** Work happens on a branch, in commits that each pass the checks below on their own. `docs/roadmap.md` names the branch in use.

## Naming conventions

| Thing | Convention | Example |
|---|---|---|
| Table | plural snake_case | `telemetry_readings` |
| Model | singular StudlyCase | `TelemetryReading` |
| Column | snake_case | `packet_loss_pct` |
| Foreign key | `{singular_table}_id` | `access_point_id` |
| Boolean column | `is_` or `has_` prefix | `is_demo`, `is_critical` |
| Timestamp column | past-tense verb + `_at` | `resolved_at`, `last_seen_at` |
| Percentage column | `_pct` suffix, `decimal(5,2)` | `channel_util_pct` |
| Route name | dot notation, role-prefixed | `engineer.tickets.show` |
| Blade component | kebab-case | `<x-status-badge>` |
| Service class | noun + `Service` | `TicketService` |
| Artisan command | `atlas:` prefix | `atlas:collect-telemetry` |
| Enum | singular StudlyCase, backed by string | `TicketStatus::InProgress` |

## Never do these

- **Never create a second database** for mock or test data. One schema, one database, tagged rows. See ADR-0003.
- **Never add a repository interface** for an Eloquent model. Eloquent is already the data-access layer. See ADR-0001.
- **Never hardcode arrays of fake data** in a controller, service, or Blade file. Seeders and factories only. See `docs/05-data-strategy.md`.
- **Never write a `match` on a tone outside `app/Support/Tone.php`.** One file owns tone to Tailwind classes, one method per surface. A second mapping is how `urgent` becomes two different reds.
- **Never use an enum column** (`$table->enum()`). Use a `string` column cast to a PHP backed enum. See ADR-0004.
- **Never use `float` for a number a user reads.** Use `decimal`.
- **Never use `timestamp` for a column recording when something happened.** Use `dateTime`. MariaDB, which Atlas ran on until 2026-10-22, gave the *first* `timestamp` column in a table an implicit `ON UPDATE CURRENT_TIMESTAMP`, so it was silently rewritten by any UPDATE that did not name it — this destroyed `tickets.opened_at`, and with it the SLA baseline, on every status transition. `created_at` / `updated_at` are the exception: being touched automatically is their job. Run `php artisan atlas:check-schema` after any migration.
- **Never add a global Eloquent scope** that hides demo rows. It will silently hide data during a demo.
- **Never install a package** without an ADR justifying it.
- **Never write `register` routes or self-signup.** Accounts are created by administrators only.
- **Never build a Tailwind class from a variable.** `"bg-{$colour}-50"`, or prefixing a class string with `str_replace`, produces a name Tailwind's scanner never sees. The class is purged from the build and the element renders **completely unstyled, with no error anywhere**. Write every class out in full. *This trap has been hit twice — once in the very file that documents it.*
- **Never nest a Blade comment inside a Blade comment.** The inner closing token ends the outer one, and everything after it becomes live template code. A usage example in a component docblock then gets compiled and evaluated. Keep examples as plain indented text.
- **Never run `composer update`.** It drifts dependencies off the committed lock file and can pull a Laravel version ADR-0008 rules out. Use `composer install`.
- **Never let a component query the database.** Components receive data as props. That is why moving a device from the simulator to a real probe agent touches no view.
- **Never put a privilege column in `$fillable`.** `role`, `is_active` and `is_demo` on `User`, and `risk_score` / `risk_band` / `is_demo` on the asset models, are written by the system — never from request input. A mass-assigned `role` turns any profile form into privilege escalation.

---

## Before you commit

Four commands, in this order. Each catches something the others do not.

```bash
php artisan view:clear     # compiled views are Tailwind "source" — see below
npm run build
vendor/bin/pint            # the project has no pint.json; the Laravel preset is the standard
php artisan test --display-deprecations
```

**Why `view:clear` first.** `./storage/framework/views/*.php` is in the Tailwind `content` array, so **compiled Blade views count as source**. Build output therefore depends on view-cache state, and a deleted view keeps contributing classes until its compiled artifact is cleared. Measured on identical source: 42 KB cleared, 54 KB cached.

**Why `--display-deprecations`.** Warnings print above the summary line. Filtering test output down to `PASS|FAIL|Tests:` hides them — that is how five PHPUnit deprecations went unnoticed for a whole stage.

**A change to a screen or its JavaScript** also runs `npm run test:browser`, with Docker running. It starts a stack of its own and never touches the one you work in. See `docs/07-testing.md`, "Browser tests".

## Verifying your work

**A green test suite does not mean the page works.** Feature tests assert on rendered HTML; they cannot evaluate CSS, layout or JavaScript. Two real defects have shipped past a fully green suite:

- a sidebar that sat **off-screen on every desktop screen** — the class was in the markup, it just lost the cascade
- an authorisation guard that **failed open** — the test assigned a PHP `false` where the database returns `int(0)`

**A route whose tests only assert failures has never been rendered.** M3 shipped three 500s onto routes that all had tests — every one of which asserted a 403 or a redirect, so no test ever fetched the page successfully. Before calling a screen done, check that at least one test asserts `assertOk()` on it, in its *empty* state as well as its populated one. Half of these bugs only appear when a collection is empty, which is what every screen looks like on the day it ships.

For anything visual or stateful: open it, and **measure the DOM rather than trusting a screenshot**. When the browser pane is not displayed its compositor pauses, so screenshots can be stale frames and CSS transitions never advance. `getBoundingClientRect()` tells the truth; a picture may not.

`/dev/gallery` renders every component and is registered only when `APP_ENV=local`. Add to it rather than building a throwaway review page — that scaffold has been built and deleted twice already.

## Editing files from the shell

`sed` and `perl` **silently mangle PHP namespaces and Blade syntax**. `\E`, `\U`, `\C` and `$var` are all interpreted, so `App\Enums\UserRole` comes out as `AppnumsSERROLE` and the command still reports success. This has happened six times in this project.

Use an editor tool for anything containing `\` or `$`. If you must use the shell, write backslashes as `\x5c` — and always print the result back to check it applied.

---

## Keeping these docs true

Documentation that drifts is worse than none, because people trust it.

- **A decision that changes how code is written** → write an ADR in `docs/decisions/`, then update the affected doc.
- **A small call made in passing** → one line in `docs/progress/decision-log.md`.
- **A schema change** → update `docs/04-database.md` in the *same* commit as the migration.
- **A new requirement** → give it an ID in `docs/01-requirements.md`. Requirements without IDs cannot be tested or traced.
- **An open question resolved** → update its status in `docs/02-open-questions.md`; do not delete it. The history explains why the code is the way it is.

When you change a doc, update the `Last updated` line at its top.

---

## About this file

`AGENTS.md` is the **canonical** agent contract. `CLAUDE.md` in the same folder is a pointer to it, kept only so that tools looking for that filename find their way here. Never copy rules into the pointer — one file, one source of truth.

Different coding tools load different filenames automatically. If yours loads neither, open this file at the start of every session before asking for any code. An agent working without it will produce something that looks right and violates three conventions.
