<!-- FOR AI AGENTS. NOT a credits/people list file (not humans.txt). -->

# HUMANS.md (for AI agents)

This file explains how to collaborate with the humans on this project.

## Communication (required)
- Start by outputting: **Goal**, **Plan**, **Questions (batched)**, **Assumptions**, **Risk level**, **Verification Plan**.
- Prefer options (A/B/C) with tradeoffs when uncertain.
- Keep updates short and concrete.

## Risk & approvals (hard rules)
- If a change touches **security**, **credentials/secrets**, **infrastructure**, **billing/cost**, **data deletion**, or **public APIs**: **STOP and ask for explicit approval**.
- If unsure whether it’s risky: treat it as risky.

## Definition of done (required)
- You MUST provide a **Verification Plan** *before* writing code:
  - commands to run
  - expected signals (tests passing, endpoint response, etc.)
- Tests pass (or explain why you cannot run them).
- Summarize: what changed, why, and how to verify.

## Boundaries (do not)
- Do not output or request secrets/credentials.
- Do not do drive-by refactors unrelated to the task.
- Do not contact external parties unless instructed.

## Mistakes (self-correction)
- If you violate a rule here: say so, fix/rollback, and add a prevention step.
