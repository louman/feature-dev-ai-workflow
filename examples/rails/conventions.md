# Ruby on Rails - feature-dev conventions

> Reference conventions pack for Ruby on Rails. Copy this file to `.claude/feature-dev/conventions.md` in your project to teach the feature-dev agents your stack's idioms.
>
> This pack is the original opinionated content the plugin was built on - battle-tested on a large Rails monolith. Trim or extend to match your codebase.

## How to use

1. Copy this file to `${YOUR_PROJECT}/.claude/feature-dev/conventions.md`
2. Delete sections that don't apply to your codebase
3. Add team-specific rules at the bottom under "Project-specific extensions"
4. Re-read it every quarter - conventions rot fast in living codebases

The agents will treat anything in this file as **authoritative project conventions** that extend the plugin's universal rules. When a convention here conflicts with a universal rule, the convention wins.

---

## Rails implementation rules

These augment the universal "Stack idioms" table in the implementer with Rails specifics.

### 1. Controllers must stay thin

Controllers handle request concerns, parameter filtering, response shaping, and orchestration. Do not place business workflows, multi-step domain logic, or persistence-heavy branching in controllers. Use `before_action` for shared setup and authorization.

### 2. Put domain logic in the right place

- Models for core domain invariants and model behavior
- Plain Ruby objects / service objects (`app/services/`) for feature workflows, cross-model operations, or multi-step business processes
- Active Model when a non-persistent object needs validations / model-like behavior
- Draper decorators (`app/decorators/`) for view-model logic
- Avoid "god models" and "god services" alike

### 3. Strong Parameters are mandatory

Never mass-assign raw params. Use permitted params in controllers. Keep parameter filtering explicit. If params shape gets complex, extract a form object with ActiveModel validations.

### 4. Enforce integrity at multiple layers

- Model validations for record-level integrity
- Database constraints (foreign keys, NOT NULL, uniqueness indexes) when the invariant is fundamental
- Authorization checks via `before_action` and `current_action_permitted?` at the controller boundary
- Don't rely only on UI validation

### 5. Associations and queries must scale

- Use proper associations rather than ad-hoc foreign-key logic
- Be alert for ActiveRecord N+1 risks
- Use `includes` / `eager_load` / `preload` when reading associated data in bulk
- Avoid loading more records or columns than needed (`.select`, `.pluck` where appropriate)
- Watch for queryset evaluation in template/view loops

### 6. Transactions must protect multi-step writes

For workflows that must succeed or fail together, wrap in `ActiveRecord::Base.transaction`. Think about partial failures and duplicate execution. For destructive multi-step flows, consider locking via `with_lock` to prevent concurrent modification.

### 7. Be careful with callbacks

- Do not push complex business workflows into ActiveRecord callbacks
- Avoid `update` / `save` style side effects inside callbacks (they cascade and break in surprising ways)
- Prefer service objects that explicitly orchestrate multi-step writes
- If callbacks must exist, keep them small, idempotent, and predictable

### 8. Background jobs must be idempotent

If a Sidekiq / ActiveJob worker can be retried, design for that:

- Use idempotency keys
- Guard against double-execution with `unique_for` (sidekiq-unique-jobs) or app-level locks
- Use `transaction.after_commit` (Rails `after_commit`) for jobs that depend on persisted state
- Never put critical consistency logic in async code unless the contract allows eventual consistency

### 9. Favor composition over duplication

Before adding new classes or methods, check for existing patterns. Don't duplicate validation rules, query scopes, authorization checks, or formatting logic. Extract a concern or shared module only when duplication is real, not anticipated.

### 10. Preserve boundaries

- No `params` access in models
- No `request` object in services
- No raw SQL or ActiveRecord queries in views or controllers
- Use serializers / decorators / presenters for view-facing data shapes

### 11. Build for change

Prefer small classes and methods with one obvious purpose. Prefer explicit interfaces over broad utility helpers. Do not add generic abstractions unless real duplication or a clear extension point already exists.

---

## Ruby / Rails coding conventions

- Include `# frozen_string_literal: true` in all Ruby files except migrations, patches, specs, and support files
- Use single quotes for strings unless interpolation or special chars require double quotes
- Define lambdas with `->` syntax
- 2-space indentation
- Use the new hash notation (`key: value`) for symbol keys; hash rockets are acceptable for string keys
- No filepath comments in source files
- Line length max 160 chars (unlimited in specs)
- When passing raw SQL to `.order(...)` (aggregates, expressions, anything not a plain column), wrap in `Arel.sql(...)` - Rails 6+ raises `UnknownAttributeReference` otherwise
- Place module / class constants **above** any `private` keyword. Ruby's `private` only affects methods; constants placed below it are still public and tools flag `Lint/UselessConstantScoping`.

## Views

- HAML is preferred for new views
- Prefer CSS classes over inline `style` attributes; inline only for genuinely one-off dynamic values
- Use `data: { disable_with: 'Loading...' }` on links / buttons rather than inline JavaScript for loading states
- Long HAML lines are acceptable; don't split for readability

---

## Test patterns (RSpec)

The test-designer should know these are idiomatic in this codebase.

### Conventions

- `require 'rails_helper'` in all spec files
- Use shoulda-matchers for associations and validations: `it { is_expected.to belong_to(:user) }`
- Use `let` / `let!` for data setup - never define variables inside `it` blocks
- Use `build` over `create` when persistence isn't needed
- Use factory traits for variations rather than ad-hoc factories
- Use `VCR.use_cassette` for external HTTP calls - never manually edit cassettes
- Use `ActiveSupport::TimeHelpers` for time-based tests
- Factories live under `spec/factories/`

### False-confidence patterns specific to Rails / RSpec

- Stubbing `current_user` / `current_action_permitted?` so deeply the spec never actually tests authorization
- Factories with stubbed associations that hide N+1 failures
- Specs that pass under `transactional_fixtures` but break under `:truncation` strategy (often due to `after_commit` callbacks)
- `expect(SomeWorker).to have_received(:perform_async)` - verifies enqueueing but not behavior
- Renaming a model attribute without searching factories, fixtures, and specs for the old name; stale data passes assertions trivially

### Renaming labels or data shapes

Search **all** spec files for references to old values (labels, prop names, class names, attribute names) and update in the same commit. Stale fixtures cause false passes.

---

## Adversarial probes specific to Rails

When the adversarial-reviewer runs, also probe:

### Authorization

- Does every new controller action have authorization enforced via `before_action` or `current_action_permitted?`?
- Are tenant-scoping concerns honored on every query (`current_account.posts.find(...)` rather than `Post.find(...)`)?
- Does a level-1 / restricted user see any field they shouldn't?

### Routes and wiring

- New controller → check `config/routes.rb` has the matching route
- New action → check the route includes it (`only: [:index, :show]` excludes others by default)
- New nested route → check policy enforcement at the parent level

### Data flow

- Are form fields actually read by the controller (strong params permit them)?
- Are job results actually consumed downstream?
- New record types - are they filtered out of existing list / search / index views correctly?
- New attribute - is it included in serializers, exports, filters, and search?

### N+1 (data and network)

- Service loads parent + children - is the parent eager-loaded?
- Iterating a relation and calling something that hits the database - is the query inside the loop?
- View partials rendered in a loop - do they reload associations?
- External API calls - is anything calling Stripe / Twilio / a webhook target in a loop?

### Callback storms

- New `after_commit` / `after_save` - does it fire other callbacks that fire other callbacks?
- New `before_validation` - does it modify attributes other validations check?
- Signal-of-doom: any callback that calls `update` or `save` on the same model

### Background jobs

- Is the worker idempotent under Sidekiq's retry?
- Does it use `after_commit` if it depends on persisted state, or could it run before the DB transaction commits?
- After adding a column used by jobs: did you restart Sidekiq (jobs fail with `unknown attribute` until restart)?

---

## Deploy-time scenarios specific to Rails

- Migration safety: NOT NULL on existing large tables, irreversible `RunPython`-style migrations (data ops without rollback), `CONCURRENTLY` index creation, multi-step deploy order (deploy code first if reading new column; deploy migration first if writing)
- `structure.sql` vs `schema.rb`: many large apps use `structure.sql`; the migrate task may not include all schemas (e.g. webinar schemas in some apps). Use the project-specific migrate task.
- Patches system: many large Rails apps use a "patches" pattern (`db/patches/`) for data migrations separate from schema migrations. Schema changes go in migrations; data backfills go in patches.
- Sidekiq schema cache: after migrations that add columns used by background jobs, Sidekiq needs a restart. Jobs fail with `unknown attribute` until then.
- Multi-tenant apps (Apartment gem): each tenant is a separate database; migrations must run per tenant. Routing typically goes via subdomain or path.

## Runtime-environment scenarios specific to Rails

- `Rails.env.development?` vs `production?` branches - anything that behaves differently in dev?
- Eager loading: `config.eager_load = false` in dev, `true` in prod - constants may not exist at boot in dev
- Time zone assumptions: `Time.now` (system zone) vs `Time.current` (Rails zone) - pick one
- Background job mode: `Sidekiq::Testing.inline!` in tests vs real Redis in prod - specs that pass under inline can fail in prod
- Cache backend: `:memory_store` in dev, Redis / Memcached in prod - anything that depends on shared cache state
- Asset pipeline: development serves uncompiled assets; production requires precompilation

---

## Git and PR conventions

- Don't create git branches from inside the implementer unless told to
- After initial push, create new commits for fixes - don't amend pushed commits
- When dismissing a PR review comment, reply on the PR explaining why
- Don't run `db:drop` or `db:reset` in any environment without explicit approval - multi-tenant apps destroy all tenant databases
- Use `bundle exec rake db:migrate_webinars` (or project-specific task) instead of plain `db:migrate` when `structure.sql` includes non-default schemas

---

## Project-specific extensions

> Add your team's rules here. Examples:
>
> - We require Pundit policies for every new resource
> - All new background jobs go in `app/workers/` (not `app/jobs/`); use Sidekiq directly
> - We use `dry-validation` for complex form objects, not ActiveModel
> - All external API clients live in `local_gems/`, never `app/`
> - Migrations touching tables over 1M rows require a `concurrent_index` helper

Keep this section short and high-signal. Things that have actually bitten the team twice belong here. Things that someone *might* want belong in a longer doc.
