# Conventions - bring your own stack opinions

The agents in this plugin ship with **universal** implementation rules. Things like "keep request handlers thin", "schema is the contract", "guard against load amplification." These transfer across stacks because they're principles, not idioms.

But every codebase also has **specific opinions** that belong in code review: Rails has `current_action_permitted?` checks, Django has migration safety patterns, Spring has `@Transactional` self-invocation traps, Next.js has hydration rules. The agents can't know these by default. You can teach them.

## How it works

If a file exists at:

```
${CLAUDE_PROJECT_DIR}/.claude/feature-dev/conventions.md
```

every agent in this plugin reads it on dispatch and treats its contents as **authoritative project conventions** that extend the universal rules. The planner uses it when scoping risks. The implementer uses it when choosing where code goes and which checks to run. The adversarial-reviewer uses it to know which probes are stack-specific. The test-designer uses it to know which test patterns are idiomatic in this codebase.

The file is **opt-in**. If it doesn't exist, agents fall back to universal rules only.

## What to put in it

Anything a senior reviewer on your team would say in a PR but that isn't in the language spec or the framework docs. Concretely:

- **Implementation idioms** - what your stack calls a service, how strong-typed inputs work, naming conventions, where domain logic lives
- **Testing patterns** - which test framework, fixture/factory conventions, common false-confidence shapes in this codebase
- **Failure modes specific to this stack** - Hibernate flush timing, Celery on_commit ordering, RSC hydration mismatches, goroutine context propagation
- **Authorization shape** - how auth is enforced, what to check, where it lives (annotations, middleware, decorators, callbacks)
- **Database / persistence rules** - migration safety, transaction boundaries, ORM gotchas
- **Background work** - which queue, how idempotency is enforced, retry semantics

Keep it focused. A 500-line conventions file is a maintenance liability. Aim for the 50-150 lines that capture the lessons your senior engineers would otherwise repeat in every review.

## How agents reference it

When a convention conflicts with a universal rule, **the convention wins** (it's project-authoritative). When a universal rule has no convention-side guidance, the universal rule applies as-is. Agents are told this explicitly.

## Reference packs

The [`examples/`](../examples/) directory ships reference conventions packs for common stacks. They're starting points - copy one to `.claude/feature-dev/conventions.md` in your project and trim/extend.

Currently shipped:

- [`examples/rails/conventions.md`](../examples/rails/conventions.md) - Ruby on Rails (the stack this plugin was built on)

PRs adding Django, Spring, Next.js, Go, and other reference packs are welcome.

## Writing your own pack

If you write a conventions file for your team or open-source one for a stack:

- Keep it under ~200 lines if you can
- Lead each section with the principle, then list the idioms
- Cite real bug classes ("we had X happen twice" beats "be careful with X")
- Don't restate the universal rules - extend them

The point is leverage: the more your `conventions.md` captures, the less every reviewer agent has to guess.
