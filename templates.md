# Harness Engineering Plan — Templates

## Milestone Roadmap Details

### M0 - Planning Gate

Purpose: establish the plan before implementation begins.

Responsibilities:
- define feature goal, non-goals, safety boundaries;
- create implementation plan and task board;
- identify existing code/docs/contracts;
- decide milestone shape.

Example TaskNodes:

```text
M0-T01 Create implementation plan
M0-T02 Create task board
```

Gate: Plan and task board exist; M1 can start without guessing field names, scope, or safety boundaries.

### M1 - Contract Foundation

Purpose: freeze names, schemas, statuses, input/output boundaries, safety metadata, and test matrix before implementation.

Responsibilities:
- define output contract and safety metadata;
- define input snapshot and freshness/degradation contract;
- define fixture/test matrix;
- update architecture/interface docs with reserved stage and boundaries.

Example TaskNodes:

```text
M1-T01 Define output contract and safety metadata
M1-T02 Define input snapshot and freshness/degradation contract
M1-T03 Define fixture and test matrix
M1-T04 Update architecture/interface docs with reserved stage and boundaries
```

Parallelism: High. All M1 tasks depend on M0 but should not depend heavily on each other if M0 is clear.

Gate: Contracts/docs/tests define stable names and boundaries. Implementation tasks no longer need to invent schema fields or safety semantics.

### M2 - Input Adapters

Purpose: normalize upstream/cache/source data into a stable input contract.

Responsibilities:
- read existing source/cache helper outputs;
- normalize missing/stale data;
- preserve timestamps, freshness, and degradation reasons;
- aggregate per-source input snapshots into a unified document.

Example TaskNodes:

```text
M2-T01 Implement Source A adapter
M2-T02 Implement Source B adapter
M2-T03 Implement Source C adapter
M2-T04 Implement input aggregator and degradation summary
```

Parallelism: High. Each source adapter can be implemented independently once M1 contracts exist.

Gate: All adapters pass unit tests. Aggregated input documents preserve source health and degrade safely instead of fabricating success.

### M3A - Evidence Scorers

Purpose: convert normalized inputs into independent, auditable evidence items.

Responsibilities:
- classify proximity or trigger candidates;
- score each source independently;
- produce evidence items with source, direction, confidence/strength, reason, and timestamps;
- preserve degraded reasons;
- avoid final decision logic inside individual scorers.

Example TaskNodes:

```text
M3A-T01 Implement proximity / trigger candidate classifier
M3A-T02 Implement Source A evidence scorer
M3A-T03 Implement Source B evidence scorer
M3A-T04 Implement Source C evidence scorer
```

Parallelism: High after M1/M2. Scorers should be independent and produce a common evidence contract.

Gate: Independent evidence scorers pass unit tests and produce auditable evidence without mutating upstream data.

### M3B - Resolver & Document Builder

Purpose: combine evidence into final status decisions and produce the feature document.

Responsibilities:
- resolve aligned evidence;
- detect conflicts and invalidations;
- preserve degraded source reasons;
- produce final per-item/per-symbol summaries;
- preserve upstream fields unchanged;
- keep safety metadata explicit.

Example TaskNodes:

```text
M3B-T01 Implement conflict and invalidation resolver
M3B-T02 Implement document builder and summary aggregator
```

Parallelism: Medium. Resolver usually comes before document builder if the document builder depends on final status semantics.

Gate: Resolver and document builder pass status tests covering waiting, candidate, confirmed, rejected, conflicted, and degraded states.

### M4 - Product Surface Integration

Purpose: connect the completed core behavior into the runtime pipeline, APIs, UI, notifications, and docs.

Responsibilities:
- add a new pipeline stage or runtime step;
- persist input/output snapshots;
- expose the result through existing detail APIs;
- update frontend/shared types;
- render a human-readable summary;
- update notification summaries if applicable;
- update architecture/interface/runbook docs.

Example TaskNodes:

```text
M4-T01 Add runtime pipeline stage
M4-T02 Add API compatibility and snapshot tests
M4-T03 Update frontend types/components
M4-T04 Update notification summary
M4-T05 Update docs and runbook
```

Parallelism: Medium-high. API/frontend/notify/docs can often run in parallel after the pipeline stage contract is stable.

Gate: The new capability appears in runtime snapshots and product surfaces without changing safety boundaries or breaking existing APIs.

### M5 - Integration & Verification

Purpose: final gate after all implementation waves are integrated.

Responsibilities:
- verify all task outputs are integrated;
- run full test suite, compile/typecheck;
- run bounded smoke validation and safety scan;
- confirm no unresolved dirty source changes remain;
- record final evidence.

Example TaskNodes:

```text
M5-T01 Verify integrated diff and task completion
M5-T02 Run full validation and safety scan
M5-T03 Run bounded smoke test
```

Parallelism: Controlled serial gate. M5 is intentionally not a broad parallel implementation wave.

Gate: Full validation passes, bounded smoke passes, safety scan is clean, and final evidence is recorded.

---

## Generic Task Board Structure

```markdown
# <Feature Name> Task Board

## Board State

**Feature:** <feature name>

**Active Milestone:** M0 - Planning Gate

**Active Layer:** 1

**Global Status:** planned | in_progress | complete | blocked

**Global Safety Boundary:** <explicit boundary>

**Core Rule:** <one sentence invariant>

## Milestone Overview

| Milestone | Purpose | Parallelism Expectation | Status | Gate |
|---|---|---:|---|---|
| M0 | Planning Gate | n/a | planned | Plan + taskBoard saved |
| M1 | Contract Foundation | high | planned | Contracts/docs/tests stable |
| M2 | Input Adapters | high | planned | Inputs normalize missing/stale data |
| M3A | Evidence Scorers | high | planned | Independent scorers pass tests |
| M3B | Resolver & Document | medium | planned | Final document statuses pass tests |
| M4 | Product Integration | medium-high | planned | Runtime/API/UI surfaces expose output |
| M5 | Verification | serial gate | planned | Full validation + smoke + safety clean |

## Global Validation Commands

```bash
<test command>
<compile/typecheck command>
```

## Global Done Conditions

- [ ] All milestone gates complete.
- [ ] Runtime smoke proves feature is visible.
- [ ] Safety boundary intact.
- [ ] Tests and compile/typecheck pass.
- [ ] Final evidence recorded.

---

# TaskNode Tree

## Root TaskNode: <ROOT>

**Title:** <feature title>

**Status:** planned

**Children:** M0, M1, M2, M3A, M3B, M4, M5
```

---

## Integration Gate Checklist

Use this checklist before advancing to the next milestone:

- [ ] All required TaskNodes are done.
- [ ] Each TaskNode has validation evidence.
- [ ] No implementation work remains unreviewed.
- [ ] No unresolved merge or integration conflicts.
- [ ] Shared files were synthesized intentionally, not overwritten by last writer.
- [ ] Targeted tests pass.
- [ ] Full milestone validation passes.
- [ ] Compile/typecheck passes where applicable.
- [ ] Safety scan is clean.
- [ ] Docs/API/schema references are updated.
- [ ] Runtime smoke passes if the milestone changes runtime behavior.
- [ ] Local secrets/configs/runtime artifacts are excluded.
- [ ] Checkpoint is recorded.

---

## Safety and Non-Goal Template

Every feature should explicitly state what it must not do:

```markdown
## Safety Boundaries / Non-Goals

This feature must not:

- read or expose local secrets, tokens, cookies, private config, or credentials;
- commit runtime data, caches, logs, database files, or generated build output;
- change unrelated upstream scoring semantics;
- introduce execution capabilities outside the feature boundary;
- degrade existing API compatibility unless explicitly approved;
- fabricate successful output when source data is missing or stale.
```

For observe-only analysis systems, add:

```markdown
- no order execution;
- no wallet/private-key access;
- no private exchange trading calls;
- no executable entry/exit/SL/TP instructions;
- analysis output must remain advisory/diagnostic only.
```

---

## Validation Evidence Template

Every completed milestone should record evidence:

```markdown
## Done Evidence

- Implemented files:
  - `src/...`
  - `tests/...`
- Targeted validation:
  - `<command>` → passed, N tests
- Full validation:
  - `<command>` → passed
- Smoke validation:
  - `<what was exercised>` → passed
- Safety scan:
  - clean; no secrets or prohibited capability found
- Checkpoint:
  - `<commit hash or artifact id>`
```