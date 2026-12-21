# Assumptions

Record an assumption when a decision, implementation step, or interpretation would change if it were wrong. Use this template at experiment scope, or at project scope for assumptions shared across experiments. Give each assumption a stable ID in its owning file. When linking across files, include the path as well as the ID.

## A-001

- Assumption and scope: <what we are treating as true, and where it applies>
- Introduced by: <User or Agent, and who if useful>
- Source: <specific message, document section, code, or run that led to it. If inferred without a source, say so>
- Reason for adopting it: <required for an agent-made assumption. Explain why it is reasonable to proceed under it and what would change if it were wrong>
- Status: <untested / supported within scope / contradicted / superseded>
- How to check: <smallest useful check, what would change the status, and link to any evidence>
- Related decisions: <links to DECISIONS.md entries by ID, if any>

A user-supplied assumption still needs evidence to count as supported. When evidence changes, update the status, link the result, and revisit the decisions and steps that rely on it. Keep the original assumption and link any replacement by ID.
