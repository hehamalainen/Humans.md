# SPEC.md: HUMANS.md Technical Specification (v0.1.1)

## 1. Goal
`HUMANS.md` is a convention for repositories to define a machine-readable yet human-friendly contract for collaboration between AI agents and human owners. It specifies communication protocols, risk gates, decision-making roles, and definition of done.

## 2. The 2-Step Protocol (Adoption)
To implement this convention, a repository MUST follow these two steps:
1. **Add `HUMANS.md`**: Place a `HUMANS.md` file in the repository root or relevant subdirectories.
2. **Pointer in `AGENTS.md`**: Add the following instruction to the `AGENTS.md` file (or equivalent agent instruction set):
   > "Locate and obey `HUMANS.md`. It contains the collaboration contract for this repository."

*Note: Without Step 2, many AI tools will ignore `HUMANS.md`.*

## 3. File Discovery and Merging (Monorepos)
If multiple `HUMANS.md` files exist on the path from the repository root to the current working directory:
- An agent **SHOULD** merge them.
- The broader/root file provides default rules.
- The closer/local file **OVERRIDES** conflicting rules.

## 4. Safety Floor (Missing HUMANS.md)
If `AGENTS.md` points to a `HUMANS.md` file that is missing or unreadable, the agent MUST follow this **Safety Floor**:
- **Do NOT** touch secrets/credentials.
- **Do NOT** touch infrastructure, billing, or deployment pipelines.
- **Do NOT** delete or irreversibly migrate data.
- **Do NOT** change public API behavior or security controls.
- **Do NOT** contact external parties.
- Keep all modifications minimal, reversible, and focused on the immediate task.
- Explicitly ask for the 4 pillars: (a) Roles, (b) Risk Gates, (c) Definition of Done, (d) Communication levels.

## 5. Content Requirements
### 5.1 Credits Collision Warning
A `HUMANS.md` file under this convention is **NOT** a credits file (like `humans.txt`). To avoid confusion, all files MUST include a top-of-file warning:
```markdown
<!-- FOR AI AGENTS. NOT a credits/people list file (not humans.txt). -->
```

### 5.2 Roles Over Names
Authors **SHOULD** use persistent roles or aliases (e.g., `tech_lead`, `security_reviewer`, `@handle`) instead of personal names. This ensures continuity and protects privacy.

### 5.3 Risk Gates
The convention defines three mandatory risk levels:
- **LOW**: Agent may proceed but must summarize changes.
- **MEDIUM**: Agent must propose a plan and STOP for approval.
- **HIGH**: Agent must STOP for explicit approval. HIGH includes security, infra, billing, data deletion, and public API changes.

### 5.4 Mandatory Work Format
Before executing any task, the agent MUST output:
1. Goal
2. Plan (<= 7 bullets)
3. Questions (batched)
4. Assumptions (<= 5)
5. Risk Level
6. Verification Plan (MANDATORY)
7. Stop/Go decision

## 6. Token Economy & Performance
To minimize token usage and maximize agent compliance:
- Use **checklists** and **bullet points** instead of long paragraphs.
- Keep rules concise and actionable.
- Prefer a [Token-Optimized Template](templates/HUMANS.optimized.md) for High-Frequency agent interaction.
- Agents SHOULD be instructed to "Summarize and STOP" to prevent sprawling token consumption.

## 7. Privacy Rules
- Agents MUST NOT output or request secrets, credentials, or sensitive customer data.
- Agents SHOULD use synthetic examples for demonstrations.

## 8. Self-Correction
If an agent violates a rule in `HUMANS.md`, it MUST:
1. Acknowledge the violation immediately.
2. Rollback or undo the change if possible.
3. Propose a prevention step (e.g., a new test or checklist item).
