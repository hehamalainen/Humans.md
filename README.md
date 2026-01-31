# HUMANS.md: The Human-Agent Collaboration Protocol

AI agents are fast, but they don't always know when to stop. `HUMANS.md` is a simple convention that tells agents how to collaborate with you: what to ask, what to automate, and when to wait for a "Go" from a human.

## 🚀 Copy/Paste Pack (Start Here)

Adoption takes 30 seconds. Paste these two blocks and your agents will immediately align with your project's risk gates.

### 1. Create `HUMANS.md` in your repo root
```markdown
<!-- FOR AI AGENTS. NOT a credits/people list file (not humans.txt). -->

# HUMANS.md (for AI agents)

## Communication (required)
- Start by outputting: **Goal**, **Plan**, **Questions (batched)**, **Assumptions**, **Risk level**, **Verification Plan**.
- Keep updates short and concrete.

## Risk & approvals (hard rules)
- If a change touches **security**, **credentials/secrets**, **infrastructure**, **billing/cost**, **data deletion**, or **public APIs**: **STOP and ask for explicit approval**.
- If unsure whether it’s risky: treat it as risky.

## Definition of done (required)
- You MUST provide a **Verification Plan** *before* writing code:
  - commands to run
  - expected signals (tests passing, endpoint response, etc.)
- Summarize: what changed, why, and how to verify.

## Mistakes (self-correction)
- If you violate a rule here: say so, fix/rollback, and add a prevention step.
```

### 2. Update `AGENTS.md` (The Bridge)
Paste this to ensure any agent (Cursor, Claude, Codex) knows where to find the rules:
```markdown
## Human collaboration contract (HUMANS.md)

Locate, read, and obey `HUMANS.md` in this repo root or nearest parent. Follow it for communication, approvals, risk gates, and definition of done. 

If `HUMANS.md` is missing: **Do NOT touch secrets, infra, billing, or data deletion without explicit approval.** Keep scope minimal and reversible.
```

---

## Why use HUMANS.md?
Standard AI instructions are often too broad or too narrow. `HUMANS.md` provides:
- **Safety Floor**: Hard rules against touching secrets or billing without a human's OK.
- **Protocol**: Forces agents to think through a plan and verification *before* they start.
- **Merge Logic**: Works perfectly in monorepos (local rules override global rules).
- **Token Efficiency**: Optimized templates available for heavy usage.

> [!NOTE]
> **Trust & Limitations**: This convention relies on the agent's ability to follow text instructions. While most modern LLMs (Claude 3.5, GPT-4, etc.) are highly compliant, this is not a technical sandbox or hard security permission system. It is a social contract for your repository.

## Explore Templates
- [Minimal](templates/HUMANS.minimal.md): Fast and effective.
- [Optimized](templates/HUMANS.optimized.md): For agents that parse checklists better.
- [Enterprise](templates/HUMANS.enterprise.md): Rules for high-stakes environments.
- [OSS](templates/HUMANS.oss.md): For community-driven projects.

## Documentation
- [Technical Specification (SPEC.md)](SPEC.md)
- [Frequently Asked Questions (FAQ.md)](FAQ.md)
- [Changelog (CHANGELOG.md)](CHANGELOG.md)

## License
MIT
