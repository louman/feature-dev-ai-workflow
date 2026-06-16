# Reference convention packs

Each subdirectory here is a **ready-to-use conventions pack** for a specific stack. They're the starting points the agents work best with - copy one to your project's `.claude/feature-dev/conventions.md` and trim or extend from there.

## Available packs

| Stack | Path | Status |
|-------|------|--------|
| Ruby on Rails | [`rails/conventions.md`](./rails/conventions.md) | Battle-tested on a large monolith |

## Wanted

PRs welcome for these stacks. The audit pass already flagged what's missing from the universal rules for each:

- **Python / Django** - migration safety, signals + `transaction.on_commit`, settings drift, queryset laziness, factory_boy / pytest-django patterns
- **TypeScript / Next.js** - hydration mismatches, RSC fetch waterfalls, server actions with Zod validation, App Router conventions
- **Java / Spring Boot** - `@Transactional` propagation and self-invocation, JPA fetch types, `@PreAuthorize` SpEL, JUnit + Mockito conventions
- **Go** - error wrapping, context propagation, goroutine lifecycle, resource cleanup, table-driven tests
- **Frontend (React, Vue, Svelte)** - accessibility, design tokens, expanded UI states, hydration, visual regression

## Pack guidelines

Good convention packs:

- **Lead with principles, then list idioms.** "Authorization at the boundary" → "in Spring this is `@PreAuthorize`."
- **Cite real failure modes.** "We had X happen twice" beats "be careful with X."
- **Stay under ~200 lines.** A 500-line pack rots fast. Keep the high-leverage rules.
- **Don't restate universal rules.** The plugin already has them. Extend, don't repeat.
- **Name the project-specific extensions section** so consumers know where to add their own.

## How a pack gets loaded

The agents look for `${CLAUDE_PROJECT_DIR}/.claude/feature-dev/conventions.md` in the consuming project. Whatever lives in that path is treated as authoritative. The packs in this directory are not loaded automatically - they're templates the consumer copies and customizes.
