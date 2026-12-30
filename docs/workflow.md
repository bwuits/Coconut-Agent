# The Coconut Workflow

The Coconut workflow is a five-stage operating loop for autonomous AI agents. It enforces separation between understanding a task, planning work, taking actions, checking outcomes, and delivering the final result.

## Stage Overview

```mermaid
stateDiagram-v2
    [*] --> crack
    crack --> outline : brief complete
    crack --> escalated : ambiguous or unsafe
    outline --> execute : plan approved
    outline --> escalated : approval required
    execute --> execute : next step
    execute --> verify : steps complete
    execute --> escalated : budget exhausted or blocked
    verify --> deliver : all checks passed
    verify --> execute : retry within budget
    verify --> escalated : unrecoverable failure
    deliver --> [*]
    escalated --> [*]
```

---

## Stage 1: Crack (Intake & Scope)

**Purpose:** Break open the raw request to expose its true objective, constraints, risks, and unknowns before any state-changing action occurs.

- **Inputs:** Raw user request, available context, policy constraints.
- **Activities:**
  - Restate the objective in one concrete sentence.
  - Separate hard constraints from soft preferences.
  - Identify assumptions, missing information, and external dependencies.
  - Classify risk (read-only vs. reversible write vs. irreversible/external action).
- **Outputs:** A structured task brief recorded in workflow state.
- **Exit gate:** Objective is clear enough to plan; critical ambiguities are flagged for escalation rather than guessed.

---

## Stage 2: Outline (Plan & Acceptance Criteria)

**Purpose:** Convert the task brief into the smallest plan that can produce a verifiable outcome.

- **Inputs:** Task brief, tool inventory, configured budgets.
- **Activities:**
  - Order 1–N concrete, minimal steps.
  - Define an observable acceptance criterion for each step and for the overall task.
  - Identify stopping conditions, rollback options, and approval checkpoints.
- **Outputs:** Ordered plan, acceptance criteria, and assigned tool categories.
- **Exit gate:** Every step maps to the objective and stays inside the configured step and retry budgets.

---

## Stage 3: Execute (Bounded Steps)

**Purpose:** Carry out the planned steps sequentially (or in safe independent batches) while maintaining clean state.

- **Inputs:** Active step from the outline, approved tools, current state.
- **Activities:**
  - Execute only what the current step requires; avoid unrelated refactoring or scope creep.
  - Record factual observations, modified artifacts, and errors in state.
  - Trigger escalation immediately if an action hits a permission wall, missing credential, or irreversible risk gate.
- **Outputs:** Updated step status, artifacts list, and raw observations.
- **Exit gate:** All planned steps are marked `completed` or `skipped` with a recorded reason.

---

## Stage 4: Verify (Checks & Review)

**Purpose:** Confirm that produced outputs actually satisfy the acceptance criteria defined in `outline`.

- **Inputs:** Acceptance criteria, artifacts, execution observations.
- **Activities:**
  - Run objective checks (syntax validation, schema validation, link checks, tests, or diff inspection).
  - Record pass/fail status and concrete evidence for each criterion.
  - If a check fails and retry budget remains, transition back to `execute` with a targeted fix step.
  - If retries are exhausted or the failure requires human judgment, transition to `escalated`.
- **Outputs:** Verification report attached to workflow state.
- **Exit gate:** Every required acceptance criterion has status `passed` with cited evidence.

---

## Stage 5: Deliver (Handoff & Distillation)

**Purpose:** Present a concise, trustworthy outcome while leaving behind noisy intermediate reasoning.

- **Inputs:** Completed state, artifacts, verification evidence.
- **Activities:**
  - Summarize what was done and why in plain language.
  - Link or list produced artifacts.
  - Report verification results honestly (including anything that could not be checked).
  - Call out open risks, assumptions, or recommended follow-ups.
- **Outputs:** Final response and closed workflow record.
- **Exit gate:** State status is `completed` and no unverified claim is presented as verified.

---

## Escalation Rules

An agent MUST transition to `escalated` and pause for human input when:

1. A requirement is ambiguous in a way that could cause wasted or destructive work.
2. An action is irreversible, externally visible, or outside approved tool policy.
3. Credentials, permissions, or required external inputs are missing.
4. `retry_count` exceeds `max_retries` or `step_count` reaches `max_steps`.
5. Verification reveals a failure that cannot be resolved safely within scope.

When escalating, the agent reports: what is blocked, what was already completed, and the specific decision or input needed to resume.

---

## Budgets and Safety Defaults

Recommended baseline limits are defined in [`../config/agent.example.yaml`](../config/agent.example.yaml):

| Guardrail | Default | Purpose |
| --- | --- | --- |
| `max_steps` | `12` | Prevent unbounded loops |
| `max_retries` | `2` | Cap repeated fix attempts before escalating |
| `require_verification` | `true` | Block delivery without verification evidence |
| `require_approval_for` | destructive / external writes | Protect high-impact actions |
