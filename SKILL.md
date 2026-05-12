---
name: harness-engineering-plan
description: >-
  Harness engineering planning skill. Decomposes software goals into milestones,
  TaskNodes, dependency-aware execution waves, stage gates, and validation evidence.
  Use when the user asks to plan a feature implementation, create a task breakdown,
  design milestones, create a TaskBoard, or structure a multi-step engineering effort.
---

# Harness Engineering Plan

Turn a vague software goal into a controlled execution system: explicit milestones, small TaskNodes, dependency-aware execution waves, stage gates, validation evidence, safety boundaries, and integration checkpoints.

The goal is to make execution boring and auditable. Every task has a target, every milestone has a gate, and every gate has evidence.

## Core Principles

### Milestones are gates, not topic buckets

A milestone represents a phase that can be validated independently. It is complete only when:

- all required TaskNodes are done with validation evidence;
- integrated behavior passes milestone-level validation;
- docs/contracts are updated;
- safety and non-goal boundaries are intact.

### Do not advance before the previous major stage is complete

The next stage starts only after the previous stage has passed its gate. Partial completion is not enough — this prevents downstream work from building on unstable contracts or undocumented assumptions.

### Tasks inside a milestone should be parallel where possible

A good milestone exposes parallel work. Serial chains longer than two tasks indicate the milestone is designed incorrectly.

Bad shape:

```text
M2
└── T01 → T02 → T03 → T04
```

Better shape — extract the shared contract into an earlier milestone:

```text
M2A - Contract/Foundation
└── T01

M2B - Parallel Implementation
├── T02
├── T03
└── T04

M2C - Integration Gate
└── T05
```

### Contracts before implementation

Implementation tasks should not invent field names, schema names, lifecycle states, or safety semantics. A strong plan starts with:

- output contract → input contract → safety boundary → fixture/test matrix → interface documentation

Then implementation tasks run in parallel against stable names.

### Integration is its own gate

Parallel task outputs should not be merged by last-writer-wins. The integration gate must synthesize accepted behavior from all completed tasks, resolve conflicts intentionally, and run milestone-level validation.

### Tests are not enough unless they prove the contract

A passing test suite is necessary but not sufficient. The gate must verify:

- expected files, API/schema fields, and degradation behavior exist;
- safety non-goals are not violated;
- docs and runtime behavior agree.

## TaskNode Model

Every executable unit is represented as a TaskNode with these fields:

```markdown
## TaskNode: M2-T03

**Title:** Short descriptive name

**Milestone:** M2 - Input Adapters

**Parent:** Root feature or parent TaskNode

**Layer:** 1

**Status:** planned | ready | running | validating | repair_needed | done | blocked | failed | abandoned

**Depends On:**
- M1-T01
- M1-T02

**Preconditions:**
- Contract names are finalized.
- Required fixtures exist.

**Input Context:**
- `path/to/file.py` — why this file matters.
- `docs/path.md` — governing design or contract.

**Expected Output:**
- Concrete files, behavior, schema, API response, UI component, or docs.

**Acceptance Criteria:**
- [ ] Checkable condition 1.
- [ ] Checkable condition 2.

**Validation Commands:**
- `pytest tests/path/test_file.py -v`
- `python -m compileall src tests -q`

**Safety Rules / Non-Goals:**
- Do not change unrelated contracts.
- Do not introduce prohibited capabilities.

**Done Evidence:**
- Test result summary.
- Commit or diff summary.
- Any manual or smoke validation evidence.
```

## TaskNode Status Flow

Normal: `planned → ready → running → validating → done`

Repair: `validating → repair_needed → running → validating → done`

Exception: `running → blocked | failed`, `blocked → ready`, `failed → abandoned | redesigned`

Parent status derived from children:

| Children state | Parent status |
|---|---|
| all done | done |
| any blocked | blocked |
| any running | in_progress |
| dependencies incomplete | pending |

## Release Wave Selection

A release wave is the set of TaskNodes that can be executed together:

```text
status == ready
AND milestone == active_milestone
AND layer == active_layer
AND all dependencies are done
AND all preconditions are true
AND no product decision is missing
AND no safety boundary is ambiguous
```

Exclude from parallel execution when tasks:

- must edit the same high-conflict central file;
- have conflicting expected outputs;
- depend on unresolved product decisions;
- require sequential safety review.

## Milestone Design Template

Each milestone should include:

```markdown
# M2 - Input Adapters

**Purpose:** Normalize upstream data into a stable internal contract.

**Parallelism Expectation:** High after M1 contracts are complete.

**Milestone Gate:** All adapters pass unit tests, missing/stale data degrades safely, integrated output matches the input snapshot contract.

**TaskNodes:**
- M2-T01: Adapter A
- M2-T02: Adapter B
- M2-T03: Adapter C
- M2-T04: Aggregator / integration helper

**Gate Validation:**
- targeted adapter tests;
- integrated contract tests;
- compile/typecheck;
- safety scan;
- docs update check.
```

## Standard Milestone Roadmap

A typical feature follows this milestone sequence:

| Milestone | Purpose | Parallelism |
|---|---|---|
| M0 | Planning Gate — plan, task board, scope, safety boundaries | n/a |
| M1 | Contract Foundation — schemas, statuses, degradation, test matrix, docs | high |
| M2 | Input Adapters — normalize upstream data into stable contract | high |
| M3A | Evidence Scorers — independent, auditable evidence items | high |
| M3B | Resolver & Document Builder — combine evidence into decisions | medium |
| M4 | Product Surface Integration — pipeline, API, UI, notifications, docs | medium-high |
| M5 | Integration & Verification — final gate, full suite, smoke, safety scan | serial gate |

Not every feature uses all milestones. Adapt the shape — but keep the invariant: **contracts before implementation, integration as a first-class gate**.

For detailed milestone descriptions and example TaskNodes, see [templates.md](templates.md#milestone-roadmap-details).

## Minimal Execution Flow

```text
1. Write M0 plan and task board.
2. Complete M1 contracts before implementation.
3. Release independent M2 input tasks.
4. Integrate M2 and pass gate.
5. Release independent M3A scorer tasks.
6. Integrate M3A and pass gate.
7. Complete M3B resolver/document builder.
8. Integrate into product surfaces in M4.
9. Run M5 full verification.
10. Record final evidence and close the feature.
```

## Design Review Questions

Before execution, review the plan:

1. Does every implementation task have a stable contract to target?
2. Are milestone gates explicit and testable?
3. Can tasks inside each milestone run in parallel?
4. If not, should the milestone be split?
5. Are safety boundaries written as hard non-goals?
6. Are validation commands known before implementation starts?
7. Are docs/API/schema updates included where needed?
8. Is integration handled as a first-class gate?
9. Is there a final smoke test proving runtime visibility?
10. Is there a clear stop condition for blocked/product-decision cases?

## Why This Works

This structure reduces ambiguity at every layer:

- milestones define phase gates;
- TaskNodes define executable units;
- dependencies define safe ordering;
- acceptance criteria define done;
- validation commands provide evidence;
- safety boundaries prevent scope creep;
- integration gates prevent parallel work from overwriting itself.

The result is an engineering harness: not just a plan, but a repeatable control structure for moving from vague intent to verified implementation.

## Reference

- Task board structure, integration gate checklist, safety/non-goal template, validation evidence template: [templates.md](templates.md)

```