# feature-dev agents

A coordinated agent pipeline for developing complex, greenfield features where the design isn't obvious and getting it wrong is expensive. Not intended for pattern-following tickets or small changes - use a simpler workflow for those.

These agents are dispatched by the `feature-workflow` skill (the **controller**). Each one does one job. The controller drives the phases.

## When to use

- New subsystems or modules with real architectural decisions
- Multi-step features spanning UI, backend, and API layers
- High-risk changes where integration gaps are likely
- Anything where you'd say "we need to think about this before coding"

## Pipeline

The order below matches the order the `feature-workflow` skill runs them.

| Phase | Agent | Role |
|-------|-------|------|
| 2 - Contract | **planner** | Produces the Feature Contract - what to build, acceptance criteria, risks. Reads the Phase 1 brainstorming output; does not re-do brainstorming. |
| 3 - Scenarios | **scenario-reviewer** | Expands the contract into a full Scenario Matrix - edge cases, failure modes, state transitions, UI states. |
| 5 - Implementation | **implementer** | Task-by-task TDD loop. Reports `DONE` / `DONE_WITH_CONCERNS` / `NEEDS_CONTEXT` / `BLOCKED`. Two-stage review per task (spec compliance + code quality). |
| 6 - Test design | **test-designer** | Derives test coverage from the matrix, not the code. Catches blind spots shared between author and tests. |
| 7 - Adversarial | **adversarial-reviewer** | Assumes the feature is broken. Hunts concrete failure paths - integration gaps, authorization holes, partial-write bugs. |
| 8 - Compliance | **spec-compliance-reviewer** | Final pass. Verifies impl + tests cover every acceptance criterion and every scenario. |

Phases 1 (brainstorming), 4 (implementation plan), and 9 (risk summary) are controller-driven and don't dispatch an agent.

The adversarial-reviewer runs before the final compliance pass on purpose: adversarial review surfaces bugs and contract gaps that compliance then verifies were fully fixed.

## Artifacts

Agents read and write to a shared folder structure in the consuming project:

```
docs/feature-contracts/<feature-name>-YYYY-MM-DD/
  contract.md       # Feature Contract (planner)
  scenarios.md      # Scenario Matrix (scenario-reviewer)
  decisions.md      # Design decisions log (planner, when needed)

docs/feature-plans/<feature-name>-YYYY-MM-DD/
  plan.md           # Implementation plan
```

## Per-agent memory (optional, project-scoped)

Each agent will read these files **from the consumer's project**, if they exist:

```
${CLAUDE_PROJECT_DIR}/.claude/agent-memory/feature-dev/<role>/MEMORY.md
${CLAUDE_PROJECT_DIR}/.claude/agent-memory/shared/MEMORY.md
```

Use these to capture project-specific lessons that should persist across features - common bug patterns in your codebase, framework gotchas, integration risks. The agents already ship with generic "Heuristics" sections inlined; the project files extend them.

The agents also read `CLAUDE.md` / `AGENTS.md` if present.

## Project conventions (separate from memory)

In addition to memory, every agent reads:

```
${CLAUDE_PROJECT_DIR}/.claude/feature-dev/conventions.md
```

if it exists, and treats it as **authoritative project conventions** that extend the universal rules. This is where stack-specific opinions live (Rails strong params, Django ORM gotchas, Spring `@Transactional` traps, Next.js hydration rules, etc.). See the top-level [`conventions/README.md`](../../conventions/README.md) for the mechanism and [`examples/`](../../examples/) for reference packs.

Memory is for lessons learned over time; conventions are for opinions you start with.
