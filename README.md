# Feature Dev AI Workflow

A multi-agent Claude Code **plugin** for building **complex, greenfield features** where the design isn't obvious and getting it wrong is expensive.

Instead of letting one agent plan, implement, test, *and* review its own work - and inherit its own blind spots at every step - this plugin splits the job across **six specialist agents** coordinated by an orchestrator skill. Each review phase uses a different agent so author bias never reviews author bias.

> On the production codebase this pipeline was built for, a spec coverage audit found **3 bugs** in a feature. An adversarial review of the same feature found **8 more, including a showstopper**. Spec audits and adversarial reviews ask different questions - this pipeline runs both, in the right order, with different agents.

## What's in the box

```
.claude-plugin/
  plugin.json                 # Plugin manifest
  marketplace.json            # Single-plugin marketplace entry
skills/
  feature-workflow/
    SKILL.md                  # The orchestrator - drives all 9 phases
agents/
  feature-dev/
    planner.md                # Phase 2 - Feature Contract
    scenario-reviewer.md      # Phase 3 - Scenario Matrix
    implementer.md            # Phase 5 - task-by-task TDD with status reporting
    test-designer.md          # Phase 6 - coverage derived from the matrix, not the code
    adversarial-reviewer.md   # Phase 7 - assume it's broken, find concrete failures
    spec-compliance-reviewer.md  # Phase 8 - verify impl + tests match the contract
    README.md                 # Pipeline overview
conventions/
  README.md                   # How to teach the agents your stack's specific rules
examples/
  rails/conventions.md        # Reference pack - Ruby on Rails (the original opinions)
  README.md                   # Pack guidelines + wanted packs (Django, Next.js, Spring, Go, frontend)
```

Each agent ships with a "Heuristics" section containing the seed lessons that justify its role. Project-specific extensions can be added in the consuming project at `.claude/agent-memory/feature-dev/<role>/MEMORY.md`.

## When to use this

Good fit:

- New subsystems with real architectural decisions
- Multi-step features spanning UI, backend, and API layers
- High-risk changes where integration gaps are likely
- Anything where you'd say "we need to think about this before coding"

Bad fit (use a simpler pattern):

- Single-file changes
- Pattern-following tickets where the design is already settled
- Hotfixes and one-line bug fixes

## The pipeline

| Phase | Driver | What happens |
|-------|--------|--------------|
| 1 - Brainstorm | controller + user | Explore 2-4 contrasting approaches, agree on one |
| 2 - Contract | `planner` | Write the Feature Contract (scope, ACs, risks) |
| 3 - Scenarios | `scenario-reviewer` | Expand into a full Scenario Matrix (edge cases, failures) |
| 4 - Plan | controller | Detailed TDD implementation plan with file paths and commits |
| 5 - Implement | `implementer` | Task-by-task TDD loop with two-stage review per task |
| 6 - Tests | `test-designer` | Design coverage from the matrix, not from the code |
| 7 - Adversarial | `adversarial-reviewer` | Assume it's broken - find concrete failure paths |
| 8 - Compliance | `spec-compliance-reviewer` | Cross-check impl + tests vs the contract |
| 9 - Risk summary | controller | Remaining risks, deferred items, full test run |

Artifacts are written into the consuming project at:

```
docs/feature-contracts/<feature-name>-YYYY-MM-DD/
  contract.md     scenarios.md     decisions.md
docs/feature-plans/<feature-name>-YYYY-MM-DD/
  plan.md
```

## Install

### Option 1 - as a plugin via marketplace (recommended)

```bash
# In any Claude Code session
/plugin marketplace add https://github.com/louman/feature-dev-ai-workflow
/plugin install feature-dev-ai-workflow@feature-dev-ai-workflow
```

Once installed, the skill is available as `/feature-dev-ai-workflow:feature-workflow` and the agents appear in `/agents` under the `feature-dev-ai-workflow:` namespace.

### Option 2 - local plugin dir (for development)

```bash
claude --plugin-dir /path/to/feature-dev-ai-workflow
```

### Option 3 - standalone (no plugin namespacing)

If you'd rather drop the files directly into a project's `.claude/` directory and skip the plugin layer:

```bash
mkdir -p .claude/skills .claude/agents
cp -R /path/to/feature-dev-ai-workflow/skills/feature-workflow .claude/skills/
cp -R /path/to/feature-dev-ai-workflow/agents/feature-dev .claude/agents/
```

The skill becomes `/feature-workflow` (no namespace prefix). Use this for personal experiments; use the plugin install for team-wide adoption.

### Verify it loaded

After install, in any Claude Code session:

```
/plugin            # plugin appears in the list
/agents            # six feature-dev:* agents appear
```

### Updates

If the `version` field in `plugin.json` is set, users only pull updates when you bump it (semver-style releases). If it's unset, every commit on the default branch is treated as a new version and `/plugin update` will pick up changes automatically.

## Use

In a Claude Code session, ask for a feature:

> "Use the feature-workflow skill to build a CSV export for the reports dashboard."

The orchestrator announces the phase, runs the right agent for that phase, and pauses for your approval at the contract and plan checkpoints. Each implementation task gets a fresh agent dispatch followed by a spec-compliance pass and a code-quality pass before the next task starts.

## Project-scoped memory (optional)

Each agent reads the following from the **consuming project**, if present:

```
${CLAUDE_PROJECT_DIR}/.claude/agent-memory/feature-dev/<role>/MEMORY.md
${CLAUDE_PROJECT_DIR}/.claude/agent-memory/shared/MEMORY.md
```

Use these to capture lessons that should persist across features - common bug patterns in your codebase, framework gotchas, integration risks specific to your stack. The agents already ship with generic heuristics; these files extend them.

When an agent makes a mistake worth not repeating, add a line. When a bug pattern keeps showing up, add it to `shared/MEMORY.md`. The pipeline gets sharper as these files get thicker.

## Bring your own conventions

The agents ship with **universal** implementation rules - principles that transfer across stacks (schema is the contract, load amplification, transactions for multi-step writes, etc.). But every codebase has **specific opinions** that belong in code review. The plugin gives you a clean place to teach them:

```
${CLAUDE_PROJECT_DIR}/.claude/feature-dev/conventions.md
```

Every agent reads this file on dispatch and treats its contents as **authoritative project conventions** that extend the universal rules. When a convention conflicts with a universal rule, the convention wins. The planner consults it for risks. The implementer consults it for idioms. The adversarial-reviewer consults it for stack-specific probes. The test-designer consults it for idiomatic test patterns.

The file is **opt-in**. If it doesn't exist, the agents fall back to universal rules only.

### Reference packs

The [`examples/`](./examples/) directory ships ready-to-use conventions packs:

| Stack | Path | Status |
|-------|------|--------|
| Ruby on Rails | [`examples/rails/conventions.md`](./examples/rails/conventions.md) | Battle-tested on a large monolith - the original opinions this plugin was built on |

Copy one to your project, trim what doesn't apply, add your team's specific rules at the bottom.

PRs adding Django, Next.js, Spring, Go, and frontend packs are welcome - see [`examples/README.md`](./examples/README.md) for the pack writing guide. The implementer agent already includes a rules-to-idioms appendix mapping each universal rule to Rails / Django / Spring / Express / Go conventions, which makes a useful starting point.

## Design notes worth keeping

Non-obvious choices that took iterations to land on:

- **The controller pastes task text into the implementer prompt** instead of having the implementer read the plan file. Reading large plans burns context and lets the agent drift; pasting the focused task keeps it scoped.
- **Reviews are two-stage per task** (spec compliance, then code quality) rather than one combined review. Combined reviews tend to skip one dimension when the other lights up.
- **Implementer status is a closed enum** - `DONE`, `DONE_WITH_CONCERNS`, `NEEDS_CONTEXT`, `BLOCKED`. Open-ended "report back" prompts produced fuzzy answers; the enum forces a decision.
- **Adversarial review runs before final compliance review**, not after. Adversarial review surfaces bugs and contract gaps; compliance then verifies they were fully fixed.
- **The Feature Contract is the source of truth across the whole workflow.** Every downstream agent reads it. Don't let it drift from reality mid-workflow - update it when the scenario matrix or adversarial review discovers gaps.
- **The bailout condition is explicit.** Two `BLOCKED` reports in a row, or three failed reviews in a row, stops the loop and escalates to the user. Don't burn agents in a loop.

## Optional skill integrations

These pair well if installed; the plugin runs fine without them:

- `superpowers:brainstorming` - Phase 1 (iterative design with visual companion)
- `superpowers:writing-plans` - Phase 4 (detailed TDD plans)
- `superpowers:test-driven-development` - Phase 5 (TDD discipline)
- `superpowers:verification-before-completion` - Phase 9 (verify before claiming done)
- `superpowers:systematic-debugging` - Phase 7 (deep investigation when adversarial review finds something gnarly)

## License

MIT - see [LICENSE](LICENSE).

## Contributing

Issues and PRs welcome. If you grow the seed Heuristics sections with lessons from running this pipeline on your stack, a PR with the additions is especially useful.
