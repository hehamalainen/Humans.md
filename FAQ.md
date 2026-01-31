# FAQ: HUMANS.md

### Is this the same as `humans.txt`?
**No.** `humans.txt` is for crediting the people who built a site. `HUMANS.md` is a set of instructions specifically for **AI agents** (like Cursor, Claude, or autonomous scripts) to follow when working in a repository.

### What is the difference between `AGENTS.md` and `HUMANS.md`?
- **`AGENTS.md`** is often used by tools to provide **technical context** (what the project is, how it's built).
- **`HUMANS.md`** is where you define the **social contract** (who approves what, when to stop, how to communicate).
By using the "Bridge Strategy," you keep technical docs separate from collaboration rules, making it easier to scale rules across teams.

### Why do I need to update `AGENTS.md`?
Most coding agents are trained to look for `AGENTS.md` or similar default files. By putting a pointer to `HUMANS.md` in there, you "bridge" the agent into your specific collaboration contract. Without the pointer, the agent might never see the `HUMANS.md` file.

### How can I verify my setup works?
Paste this prompt into your agent (Cursor, Claude-Dev, etc.) after adding the files:
> "Read the instructions in AGENTS.md. Following those instructions, locate and read HUMANS.md. Summarize the Risk Gates and tell me who the Technical Approval role is."

### What happens if I don't have a `HUMANS.md`?
If you have the bridge snippet in `AGENTS.md` but the file is missing, the convention defines a **Safety Floor**:
1. Do not touch secrets/credentials.
2. Do not touch infra/billing.
3. Do not delete data.
4. Do not touch security controls.
5. Keep changes minimal and reversible.

### Does this work in monorepos?
**Yes.** The protocol defines a "Merge Rule": agents should read `HUMANS.md` from the repo root and any parent directories of their working path. The file closest to the working directory always overrides broader rules.

### Can I use names instead of roles?
You can, but the specification recommends **roles** (e.g., `tech_lead`) to avoid issues with team churn and to keep your personal data out of AI context windows where possible.

### What is the "Verification Plan" rule?
It's a mandatory step where the agent must tell you *how* it will prove its work is correct before it starts coding. This prevents "blind" execution and ensures the agent has thought through the testing phase.
