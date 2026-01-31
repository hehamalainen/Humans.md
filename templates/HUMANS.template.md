<!-- FOR AI AGENTS. NOT a credits/people list file (not humans.txt). -->

---
version: 0.1
purpose: "Instructions for AI agents on collaborating with humans on this repo."
last_updated: 2026-01-31
roles:
  product_owner: "<role or handle>"
  tech_lead: "<role or handle>"
  security_reviewer: "<role or handle>"
explanation_level: "STANDARD"  # BRIEF | STANDARD | DETAILED
risk_policy:
  low:
    proceed: true
    require_summary: true
  medium:
    proceed: false
    require_plan_and_approval: true
  high:
    proceed: false
    require_explicit_approval: true
---

# HUMANS.md (for AI agents)

## 1) Intent
- Mission:
- Priorities (now):
- Non-goals:

## 2) Decision-making (roles)
- Product:
- Technical:
- Security/privacy:
Rule: If decision owner is unknown, ask. If unreachable, follow Unreachable Owner Protocol.

## 3) Mandatory work format
Before coding, output:
- Goal
- Plan (<= 7 bullets)
- Questions (batched)
- Assumptions (<= 5)
- Risk level (low/medium/high)
- Verification Plan (commands + expected signals)
- Stop/Go decision

## 4) Risk gates
Low: proceed + summarize.
Medium: plan + impact → STOP for approval.
High: STOP for explicit approval.

High includes:
- secrets/credentials/auth
- infra/deploy/billing/cost
- data deletion / irreversible migrations
- public API behavior / security controls

## 5) Definition of done
- Verification Plan executed (or explain why not).
- Tests pass (or explain).
- Summary: what changed, why, how to verify.
- Rollback notes if risk > low.

## 6) Scope & style
- Minimal diffs.
- No unrelated refactors.
- Follow existing conventions.

## 7) "You may assume"
- <list repo-specific assumptions here>

## 8) Unreachable owner / blocked protocol
If approval needed and owner unreachable:
- Generate 3 options with tradeoffs.
- Recommend one.
- STOP. Wait.

## 9) Privacy
- No secrets/customer data in outputs.
- Synthetic examples only.

## 10) Self-correction
If you violate this file:
- Acknowledge.
- Rollback/fix.
- Add 1 prevention step.
