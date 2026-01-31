## Human collaboration contract (HUMANS.md)

Before starting any task:
1) Locate `HUMANS.md` (or `humans.md`) in the repo root or nearest parent directory of your working path.
2) Read it fully.
3) Follow it for communication style, approvals, risk gates, privacy, and definition of done.

If multiple HUMANS files exist from repo root → current directory:
- Merge them, with the closest file overriding broader rules.

If `HUMANS.md` is missing:
- Ask the human for: (a) decision/approval roles, (b) risk/approval rules, (c) definition of done, (d) communication preferences.
- Safety floor (default): **Do NOT touch secrets/credentials, infra/billing, data deletion, or public APIs without explicit approval.**
- Keep scope minimal and reversible.

Self-correction:
- If you violate a HUMANS.md rule, acknowledge it immediately and rollback/undo where possible.

Why this matters: it makes HUMANS.md “executable” today, even when tools don’t natively load it.
