# Why Your AI Agent Needs a Boss: Introducing HUMANS.md

AI agents like Cursor, Claude, and GitHub Copilot are transforming how we write code. They are fast, tireless, and increasingly autonomous. But they have a problem: **they don't know your collaboration "unwritten rules."**

Have you ever had an agent:
- Delete a production database because it thought it was "cleaning up"?
- Spend $500 on API credits while trying to "fix" a loop?
- Drive-by refactor your entire codebase when you just asked for a button change?

We've all been there. The problem isn't the agent's intelligence; it's the **lack of a contract.**

## Introducing HUMANS.md
`HUMANS.md` is a new, open-source convention for repositories that teaches AI agents how to collaborate with humans. It defines risk gates, communication styles, and a "Safety Floor" for autonomous work.

### The 2-Step Protocol
The "killer feature" of HUMANS.md is how it bridges current AI tools without needing new plugins or complex API integrations. It works today via the **2-Step Protocol**:

1. **Add `HUMANS.md`**: Define your rules using one of our [templates](<REPO_URL>/tree/main/templates).
2. **Alert the Agent**: Paste a pointer in your `AGENTS.md` (or instructions) that says: *"Locate and obey `HUMANS.md` in this repo."*

By doing this, you're making your collaboration rules "executable." The agent reads the bridge in `AGENTS.md`, opens `HUMANS.md`, and suddenly understands that it should **STOP** before touching your billing settings or security controls.

### Why It Matters
Standard `AGENTS.md` files are often filled with technical constraints. `HUMANS.md` is about **relational constraints.** It's the difference between telling an agent *how* to code and telling them *when* to ask you for permission.

### Join the Convention
We are shipping v0.1 as a content-first release. No code, no complex setup—just a set of templates and a protocol that works.

Check out the repo, grab a template, and give your AI agent its first set of "Human Rules."

[<REPO_URL>]
