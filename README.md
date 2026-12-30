# Coconut-Agent

**A lightweight, model-agnostic specification and prompt scaffold for autonomous AI agents built around the Coconut workflow.**

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Status: Specification](https://img.shields.io/badge/Status-Specification-informational.svg)

> **Status:** Early-stage specification and repository foundation. This repository intentionally contains **no runtime application, server, or UI**—it provides the workflow specification, reusable prompt templates, state schema, and configuration defaults needed to integrate the Coconut workflow into any agent stack.

---

## Why Coconut-Agent?

Autonomous agents often fail in predictable ways: acting before understanding constraints, mixing planning with execution, skipping verification, and leaking noisy scratch context into final outputs.

The **Coconut workflow** addresses this by separating every task into five explicit, bounded stages—working from the outside in, from rough objective to verified deliverable:

```mermaid
flowchart LR
    A["1. Crack<br/>(Intake & Scope)"] --> B["2. Outline<br/>(Plan & Criteria)"]
    B --> C["3. Execute<br/>(Bounded Steps)"]
    C --> D["4. Verify<br/>(Checks & Review)"]
    D -->|pass| E["5. Deliver<br/>(Concise Handoff)"]
    D -->|retry within budget| C
    D -->|blocked or unsafe| F["Human Escalation"]
    B -->|needs clarification| F
```

| Stage | Goal | Primary Output | Exit Gate |
| --- | --- | --- | --- |
| **1. Crack** | Parse the objective, constraints, risks, and unknowns before acting. | Structured task brief | Assumptions and open questions are explicit |
| **2. Outline** | Produce a minimal, reversible plan with acceptance criteria and limits. | Step list & budget | Each step has an observable done condition |
| **3. Execute** | Run one bounded step at a time using approved tools. | Updated state & observations | Step output recorded; retry budget respected |
| **4. Verify** | Check artifacts and behavior against the acceptance criteria. | Pass/fail evidence | All required checks pass or failure is explained |
| **5. Deliver** | Distill results, verification evidence, and residual risks. | Final summary & artifacts | No unverified claims or stray scratch state |

See [`docs/workflow.md`](docs/workflow.md) for the full lifecycle specification and [`docs/architecture.md`](docs/architecture.md) for the state model, context boundaries, and extension points.

---

## Design Principles

- **Spec before software** — Keep the workflow portable across models, frameworks, and runtimes instead of coupling it to one SDK or app.
- **Explicit gates** — Every stage transition checks clear entry and exit conditions rather than relying on open-ended prompting.
- **Bounded autonomy** — Step counts, retry budgets, and escalation triggers are configured up front.
- **Evidence over assertions** — Completion requires recorded verification output, not self-reported confidence.
- **Clean handoffs** — Scratch reasoning stays out of final deliverables; only concise outcomes, changed artifacts, and open risks survive.

---

## Repository Layout

```text
Coconut-Agent/
├── README.md                              # Project overview and quick start
├── CONTRIBUTING.md                        # Contribution guidelines and checks
├── LICENSE                                # MIT License
├── .editorconfig                          # Formatting conventions
├── .gitignore                             # Common local/editor ignores
├── config/
│   └── agent.example.yaml                 # Model-agnostic default configuration
├── docs/
│   ├── workflow.md                        # Coconut workflow stage specification
│   └── architecture.md                    # State model, context, and guardrails
├── examples/
│   └── sample-state.json                  # Valid example workflow state payload
├── prompts/
│   ├── system.md                          # Core autonomous agent system prompt
│   └── stages/
│       ├── crack.md                       # Intake & decomposition prompt
│       ├── outline.md                     # Planning & criteria prompt
│       ├── execute.md                     # Bounded execution prompt
│       ├── review.md                      # Verification & retry prompt
│       └── deliver.md                     # Final handoff prompt
├── schemas/
│   └── workflow-state.schema.json         # JSON Schema (Draft 2020-12) for state
└── .github/
    ├── ISSUE_TEMPLATE/
    │   ├── bug_report.md
    │   └── feature_request.md
    ├── pull_request_template.md
    └── workflows/
        └── validate.yml                   # CI validation for JSON, YAML, and links
```

---

## Using This Repository

Because Coconut-Agent is a framework-neutral specification rather than a standalone application, you can adopt it in any LLM orchestration layer:

1. **Copy the configuration defaults** from [`config/agent.example.yaml`](config/agent.example.yaml) and adjust stage budgets, approval rules, and allowed tool categories for your environment.
2. **Load [`prompts/system.md`](prompts/system.md)** as the agent's base instruction, and inject the matching template from [`prompts/stages/`](prompts/stages/) as the agent advances through each stage.
3. **Validate run state** against [`schemas/workflow-state.schema.json`](schemas/workflow-state.schema.json) after every transition so retries, blockers, and verification evidence stay structured and auditable.
4. **Inspect [`examples/sample-state.json`](examples/sample-state.json)** for a concrete example of a completed workflow record.

### Validating Locally

With Python 3 (and optionally `jsonschema` and `pyyaml`):

```bash
python3 -m json.tool schemas/workflow-state.schema.json > /dev/null
python3 -m json.tool examples/sample-state.json > /dev/null
python3 -c "import json, jsonschema; jsonschema.validate(json.load(open('examples/sample-state.json')), json.load(open('schemas/workflow-state.schema.json')))"
python3 -c "import yaml; yaml.safe_load(open('config/agent.example.yaml'))"
```

---

## Roadmap

- [x] Define the 5-stage Coconut workflow specification and transition rules
- [x] Add reusable system and per-stage prompt templates
- [x] Provide a JSON Schema and example payload for workflow state
- [x] Add CI checks for schema, JSON, YAML, and local link integrity
- [ ] Add multi-agent handoff patterns and delegation contracts
- [ ] Expand worked examples for coding, research, and operations tasks
- [ ] Define optional adapter guidelines for common agent runtimes

---

## Contributing

Contributions that sharpen the specification, prompts, schemas, or documentation are welcome. Please read [`CONTRIBUTING.md`](CONTRIBUTING.md) before opening a pull request.

## License

Released under the [MIT License](LICENSE).
