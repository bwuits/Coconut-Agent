# Stage 4: Verify (Checks & Review)

Verify every acceptance criterion defined in **Outline** using direct evidence:

1. Run objective checks (syntax, schema validation, link integrity, tests, or diff review).
2. For each criterion, record `status` (`passed`, `failed`, or `skipped`) and cite exact evidence.
3. Distinguish between checks that actually ran and checks that could not be run.
4. If any required check fails:
   - If `retries_used < max_retries`, increment `retries_used`, add a targeted fix step, and return to **Execute**.
   - Otherwise, transition to **Escalated** with the failing evidence.

## Exit Gate

- Advance to **Deliver** only when all required acceptance criteria are `passed`.
