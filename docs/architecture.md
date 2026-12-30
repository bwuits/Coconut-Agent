# Architecture

Coconut-Agent defines a thin, runtime-independent architecture that can be hosted inside any LLM orchestration loop, CLI tool, or automation pipeline without shipping an opinionated application.

## Conceptual Layers

```mermaid
flowchart TB
    subgraph Config["Policy & Configuration"]
        YAML["agent.example.yaml<br/>budgets, approvals, tools"]
    end

    subgraph Prompts["Instruction Layer"]
        SYS["prompts/system.md"]
        STG["prompts/stages/*.md"]
    end

    subgraph State["State & Contract Layer"]
        JSON["workflow-state.json"]
        SCH["schemas/workflow-state.schema.json"]
    end

    subgraph Host["Your Runtime (External)"]
        LOOP["Orchestrator Loop"]
        TOOLS["Approved Tools"]
    end

    YAML --> LOOP
    SYS --> LOOP
    STG --> LOOP
    LOOP --> TOOLS
    TOOLS --> LOOP
    LOOP <--> JSON
    JSON -. validated by .-> SCH
```

| Layer | Repository Artifact | Responsibility |
| --- | --- | --- |
| **Policy & Configuration** | [`config/agent.example.yaml`](../config/agent.example.yaml) | Declares budgets, retry caps, approval gates, and allowed tool categories. |
| **Instruction Layer** | [`prompts/system.md`](../prompts/system.md), [`prompts/stages/`](../prompts/stages/) | Encodes behavioral rules and stage-specific prompts. |
| **State & Contract Layer** | [`schemas/workflow-state.schema.json`](../schemas/workflow-state.schema.json) | Defines the auditable JSON structure passed across transitions. |
| **Host Runtime (Out of Scope)** | External | Executes model calls, enforces permissions, persists state, and invokes real tools. |

---

## State Model

Every run tracks a single JSON state document validated against [`schemas/workflow-state.schema.json`](../schemas/workflow-state.schema.json):

- **Identity & metadata:** `run_id`, `workflow_version`, `created_at`, `updated_at`
- **Lifecycle position:** `stage` (`crack`, `outline`, `execute`, `verify`, `deliver`, `escalated`) and `status` (`in_progress`, `completed`, `blocked`, `failed`)
- **Objective & framing:** `objective`, `constraints`, `assumptions`, `risk_level`
- **Execution tracking:** `plan` (ordered steps with `id`, `title`, `status`, `notes`), `artifacts`, and `budget` (`max_steps`, `steps_used`, `max_retries`, `retries_used`)
- **Evidence:** `verification` records linking acceptance criteria to `passed`, `failed`, or `skipped` outcomes and proof
- **Handoff:** `escalation` details (when `stage == "escalated"`) and `summary` (when `stage == "deliver"`)

See [`examples/sample-state.json`](../examples/sample-state.json) for a valid end-to-end record.

---

## Context Boundaries

To keep autonomous runs focused and reliable:

1. **System instructions** remain stable across the entire run.
2. **Stage prompts** are swapped in only for the active stage, reducing conflicting guidance.
3. **Working observations** belong in step notes or scratch storage during `execute` and `verify`.
4. **Final handoffs** distill state into a short summary plus verified artifact references—raw tool logs and dead-end attempts stay out of the delivery message.

---

## Extension Points

Implementers adopting Coconut-Agent can extend it cleanly without modifying the core contract:

- **Custom tool categories:** Map logical categories in `config/agent.example.yaml` (e.g., `filesystem_read`, `vcs_write`, `validation`) to your host runtime's real tools and permission checks.
- **Domain overlays:** Append domain-specific checklists to [`prompts/stages/review.md`](../prompts/stages/review.md) while keeping the base exit gates intact.
- **State persistence:** Store validated state snapshots in memory, local files, SQLite, or an audit log service.
- **Human-in-the-loop adapters:** Route `escalated` payloads to CLI prompts, pull request comments, or chat approvals depending on your host environment.
