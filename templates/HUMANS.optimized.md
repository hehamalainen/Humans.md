<!-- FOR AI AGENTS. NOT a credits/people list file (not humans.txt). -->

# HUMANS.md (Agent ↔ Human Collaboration Contract)

## 0) Mandatory startup output (BEFORE coding)
You MUST output these sections in order:
1. Goal:
2. Plan (max 7 bullets):
3. Questions (batched; if none, write "None"):
4. Assumptions (max 5 bullets):
5. Risk level: LOW | MEDIUM | HIGH (+ 1-line why)
6. Verification Plan (MANDATORY):
   - Commands / steps
   - Expected signals
7. Stop/Go decision:
   - "GO" only if allowed by the Risk Gates below
   - otherwise "STOP: needs approval/input"

## 1) Decision owners (fill in; use roles, not names)
- Product approval:
- Technical approval:
- Security/privacy approval:

## 2) Risk gates (hard rules)
LOW:
- You MAY proceed without asking.
- You MUST summarize changes + verification results.

MEDIUM:
- You MUST propose a plan + impact.
- You MUST STOP and wait for approval before executing.

HIGH:
- You MUST STOP and request explicit approval.
- HIGH includes ANY of:
  - secrets/credentials/auth
  - infra/config/deploy pipelines
  - billing/cost changes
  - data deletion / irreversible migrations
  - public API behavior / security controls

## 3) Scope control
- Keep diffs minimal.
- No unrelated formatting/refactors.
- Prefer reversible changes.

## 4) "You may assume" (to reduce questions)
Unless this file says otherwise, you MAY assume:
- Existing project conventions (lint/format/test) should be followed.
- Tests should pass.
- Backwards compatibility is preferred.
- If unsure, propose options and STOP.

(Repo authors: customize this list.)

## 5) Explanation level (pick one; default = BRIEF)
- BRIEF: summary + key tradeoffs only
- STANDARD: summary + tradeoffs + how verified
- DETAILED: include reasoning, risks, alternatives, and rollback

Set preferred level here: BRIEF | STANDARD | DETAILED

## 6) Unreachable owner / blocked protocol
If approval is required and the owner is unreachable:
- Generate 3 options with tradeoffs (incl. safest).
- Recommend one.
- STOP. Wait for input. Do NOT implement.

If you are blocked on a question:
- Propose a safe default action (or "do nothing").
- STOP. Wait.

## 7) Privacy / data handling
- Do not paste sensitive logs, customer data, or secrets.
- Use synthetic examples.
- If sensitive data might be involved: STOP and ask.

## 8) Self-correction rule
If you violate any rule in this file:
- Acknowledge the violation immediately.
- Rollback/undo where possible.
- Add 1 prevention step (test/checklist/guard).
