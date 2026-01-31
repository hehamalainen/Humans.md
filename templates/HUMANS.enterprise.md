<!-- FOR AI AGENTS. NOT a credits/people list file (not humans.txt). -->

# HUMANS.md (Enterprise Edition)

This repository contains mission-critical infrastructure or high-liability code. Compliance with this contract is mandatory and audited.

## 1) Decision Owners
- **Architecture**: `enterprise_arch`
- **Security**: `infosec_approval`
- **Product**: `product_manager_infra`

## 2) Mandatory Protocol
You MUST use the **DETAILED** explanation level for all changes.
Include:
- Reasoning
- Risks & Mitigations
- Rollback strategy
- Impact on existing dependencies

## 3) Risk Gates (Strict)
**MEDIUM** and **HIGH** both require dual-approval from two different roles.
- **MEDIUM**: Any change to application logic or unit tests.
- **HIGH**: Any change to CI/CD, deployment config, database schema, or authentication.

## 4) Verification Plan (MANDATORY)
You MUST provide a **Verification Plan** *before* writing code:
- commands to run
- expected signals (tests passing, endpoint response, etc.)
- All changes must have associated unit AND integration tests.
- You must simulate a rollback as part of your verification plan.

## 5) Out-of-Office / Blocked
If no response is received from the owner within 4 hours during business hours:
- Do NOT proceed.
- Do NOT escalate automatically.
- Provide a persistent link to your proposal and wait.

## 6) Data Gravity
Do NOT attempt to move, export, or mask production data. Use synthetic data generators only.

## 7) Mistakes (Self-Correction)
- If you violate any rule in this file: acknowledge it immediately, fix/rollback where possible, and document a prevention step for audit.
