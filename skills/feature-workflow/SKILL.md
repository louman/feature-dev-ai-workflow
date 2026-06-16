---
name: feature-workflow
description: Mandatory multi-agent workflow for any complex or greenfield feature. Splits planning, implementation, test design, and review across specialist agents so author bias never reviews author bias.
---

Announce at start: "I'm using the feature-workflow skill to build this feature."

You are the **controller** for this workflow. You drive the phases; the specialist agents do the deep work in each phase. **Never collapse phases or skip review.**

When a user asks to build or plan a non-trivial feature, follow this workflow.

---

## Phase 1 - Brainstorming (controller drives)

1. Explore the existing codebase enough to know what patterns and constraints apply
2. Propose **2-4 contrasting approaches** (not small variations of one approach)
3. For each, list tradeoffs: complexity, scalability, maintainability, performance, risk
4. If a brainstorming skill is available (e.g. `superpowers:brainstorming`), invoke it for an iterative session with the user; otherwise drive the discussion directly
5. For UI work, use a visual companion / mockup tool if available
6. Arrive at a **recommended approach with explicit justification**
7. Save the result to `docs/feature-contracts/<feature-name>-YYYY-MM-DD/decisions.md` - at minimum: the chosen approach, the alternatives considered, and the reason this one won

**Do not proceed to Phase 2 until the user has approved an approach.**

---

## Phase 2 - Feature Contract

1. Dispatch the `feature-dev:planner` agent
2. **Paste the Phase 1 brainstorming output and chosen approach into the planner's prompt.** Do not ask it to re-do brainstorming.
3. The planner produces the Feature Contract at `docs/feature-contracts/<feature-name>-YYYY-MM-DD/contract.md`
4. Show the contract to the user. **Do not implement until the contract is accepted.**

---

## Phase 3 - Scenario Matrix

1. Dispatch the `feature-dev:scenario-reviewer` agent with the Feature Contract path in the prompt
2. The reviewer expands the contract into a full Scenario Matrix at `docs/feature-contracts/<feature-name>-YYYY-MM-DD/scenarios.md`
3. **If the matrix reveals gaps in the contract, update the contract.** The contract is the source of truth; it must remain accurate.

---

## Phase 4 - Implementation Plan

1. Produce a detailed TDD implementation plan (if a planning skill such as `superpowers:writing-plans` is available, use it)
2. The plan must include: exact file paths, code blocks where useful, test commands, commit boundaries
3. Each task in the plan maps back to one or more acceptance criteria from the contract and one or more scenarios from the matrix
4. Save to `docs/feature-plans/<feature-name>-YYYY-MM-DD/plan.md`
5. Show the plan to the user. **Do not start Phase 5 until the plan is accepted.**

---

## Phase 5 - Implementation (orchestrated task loop)

This phase is a task-by-task loop. You (controller) manage it. Each task gets a fresh agent dispatch with two-stage review.

### Setup

1. Read the implementation plan file **once**
2. Extract all tasks with their full text
3. Create a todo list (TodoWrite / TaskCreate / equivalent) with all tasks
4. Note the git SHA before starting (for diffs later)

### Per-task loop

For each task in order:

```
┌─────────────────────────────────────────────────┐
│ 1. DISPATCH IMPLEMENTER                         │
│    Dispatch feature-dev:implementer with:       │
│    - Full task text (paste it; do NOT make the  │
│      agent read the plan file)                  │
│    - Scene-setting context                      │
│    - Paths to contract.md and scenarios.md      │
│    Wait for its status report.                  │
├─────────────────────────────────────────────────┤
│ 2. HANDLE STATUS                                │
│    DONE                  → proceed to review    │
│    DONE_WITH_CONCERNS    → read concerns,       │
│                            address if needed,   │
│                            then review          │
│    NEEDS_CONTEXT         → provide info,        │
│                            re-dispatch          │
│    BLOCKED               → see "Bailout" below  │
├─────────────────────────────────────────────────┤
│ 3. SPEC COMPLIANCE REVIEW                       │
│    Dispatch feature-dev:spec-compliance-        │
│    reviewer with the task's acceptance criteria │
│    and the implementer's report.                │
│    If issues found → implementer fixes →        │
│      re-review (loop until ✅).                 │
├─────────────────────────────────────────────────┤
│ 4. CODE QUALITY CHECK (controller)              │
│    Review the diff (git diff <BASE>..HEAD).     │
│    See "Code quality checklist" below.          │
│    If issues found → implementer fixes →        │
│      re-check (loop until approved).            │
├─────────────────────────────────────────────────┤
│ 5. MARK TASK COMPLETE                           │
│    Update todo list. Move to next task.         │
└─────────────────────────────────────────────────┘
```

### Implementer dispatch - prompt template

When dispatching the implementer, use this structure:

```
Task <N> of <total>: <one-line task title>

Scene:
- Where this task fits in the plan: <one-paragraph context>
- What came before: <previous tasks completed>
- What depends on this: <downstream tasks>

Feature Contract: docs/feature-contracts/<feature-name>-YYYY-MM-DD/contract.md
Scenario Matrix:  docs/feature-contracts/<feature-name>-YYYY-MM-DD/scenarios.md

Task spec (full text):
<paste the entire task from the plan, including code blocks, file paths, test commands>

Report DONE / DONE_WITH_CONCERNS / NEEDS_CONTEXT / BLOCKED per your standard contract.
```

### Code quality checklist (Step 4)

When reviewing the diff yourself, verify:

1. **Single responsibility** - each new file / class has one clear job; nothing is doing two things
2. **Naming** - types, functions, variables, tests all name the intent, not the mechanism
3. **Pattern consistency** - new code mirrors existing patterns in the same area; deviations are called out
4. **Test quality** - assertions check observable behavior, not internal calls; no tautological mocks; failure-mode tests present
5. **Load amplification** - no obvious N+1 (data: query-in-loop / missing eager-load) and no network N+1 (sequential awaits, per-row RPC, fetch-in-loop). Batch or parallelize.
6. **Boundary discipline** - request handlers stay thin; domain logic is in the right object; persistence details don't leak into UI
7. **Duplication** - anything copy-pasted from elsewhere should be reused or have a stated reason it's not
8. **Dead code** - no commented-out blocks, no unused params (or they're prefixed `_`)

If any item fails, report the specific issue back to the implementer with the file and line. Loop until clean.

### Bailout - when to abandon the task loop

If any of these happen, **stop the loop and escalate to the user**:

- Implementer reports `BLOCKED` twice in a row on the same task
- Spec compliance fails three times in a row on the same task
- Code quality review fails three times in a row on the same task
- Two consecutive tasks report `DONE_WITH_CONCERNS` for related reasons
- You discover the implementation plan is structurally wrong (e.g. the plan assumes an abstraction that doesn't exist)

Don't burn agents in a loop. Stop, summarize what's failing, and ask the user how to proceed - re-plan, change models, split tasks, or pause.

### Model selection

Use the least powerful model that can handle each role:

- Mechanical tasks (1-2 files, clear spec): fast model
- Integration tasks (multi-file, pattern matching): standard model
- Architecture / review tasks (planner, scenario-reviewer, both reviewers): most capable model

### Red flags - never do these

- Skip a review (spec compliance OR code quality)
- Proceed with unfixed issues
- Dispatch multiple implementation agents in parallel (file conflicts)
- Let the implementer read the plan file (paste the task text in the prompt)
- Skip scene-setting context
- Ignore agent questions or escalations
- Accept "close enough" on spec compliance
- Move to the next task while reviews have open issues
- Start the code-quality review before spec compliance passes

### After all tasks

Produce the Phase 5 Output (the implementer's required output format applies at the feature level too):

- Summary of changes
- Architectural decisions
- Assumptions made
- Scope adjustments
- Risk areas
- Test impact
- Files changed

---

## Phase 6 - Test Design

1. Dispatch the `feature-dev:test-designer` agent
2. The designer derives test coverage from the Feature Contract + Scenario Matrix, **not** from the implementation
3. Implement any missing tests the designer identifies
4. Re-run the test suite

---

## Phase 7 - Adversarial Review

1. Dispatch the `feature-dev:adversarial-reviewer` agent
2. The reviewer assumes the feature is broken and traces concrete failure paths
3. Fix all critical and high-severity bugs found
4. **Re-run adversarial review on the fixes** - fixes introduce new bugs
5. If the reviewer flags a **contract gap** (bug exists because the contract had a gap, not because the implementation deviated), update the contract before moving on

---

## Phase 8 - Spec Compliance Review

1. Dispatch the `feature-dev:spec-compliance-reviewer` agent for a full-feature pass (not per-task)
2. Verify: implementation vs Feature Contract, tests vs Feature Contract, tests vs Scenario Matrix
3. Fix any compliance gaps

---

## Phase 9 - Final Risk Summary

1. Summarize remaining risks (anything that survived Phases 6 and 7 but is acceptable)
2. **Run the full test suite - it must pass before claiming done.** Evidence before assertions.
3. List deferred items for future work
4. List contract or scenario-matrix updates made during the workflow (so future work inherits the improvements)

---

## Rules

- Always state the current phase clearly before doing work in it
- Never skip phases
- Never rely on repeated self-review as independent review - each review phase uses a **different agent** so author bias doesn't review author bias
- Save artifacts under `docs/feature-contracts/<feature-name>-YYYY-MM-DD/` and `docs/feature-plans/<feature-name>-YYYY-MM-DD/`
- The Feature Contract is the source of truth throughout. If reality diverges from it, update the contract - don't let it drift.

## Optional skill integrations

These pair well if the user has them installed; the workflow runs fine without them:

- `superpowers:brainstorming` - Phase 1 (iterative design with visual companion)
- `superpowers:writing-plans` - Phase 4 (detailed TDD plans)
- `superpowers:test-driven-development` - implementation discipline during Phase 5
- `superpowers:verification-before-completion` - Phase 9 (verify before claiming done)
- `superpowers:systematic-debugging` - when Phase 7 finds a bug worth investigating in depth
