# Stage 3: Execute (Bounded Steps)

Carry out the current step from **Outline**:

1. Perform only the work scoped to the active step.
2. Use only approved tool categories from configuration.
3. Record factual observations, modified artifacts, and errors in workflow state.
4. Increment `steps_used` after each completed step and check it against `max_steps`.
5. Stop immediately and escalate if you hit a permission barrier, missing secret, or unexpected high-risk condition.

## Exit Gate

- Loop on **Execute** while planned steps remain within budget.
- Advance to **Verify** once all planned steps are `completed` or explicitly `skipped`.
- Transition to **Escalated** if blocked or budget is exhausted.
