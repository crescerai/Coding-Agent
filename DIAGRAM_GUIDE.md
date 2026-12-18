# DRAW guide

When a message starts with `DRAW:` (case-insensitive), make a diagram. This adapts the Crescer DRAW convention. For a text walkthrough, use [Show me how it works](playbooks/show-how-it-works.md).

| Prefix | Scope |
|---|---|
| `DRAW:` | Choose the simplest diagram for the question. |
| `DRAW:explore` | Trace a design, function call, data handoff, or failure path. |
| `DRAW:present` | Explain the main ideas or comparison for an audience. |

1. Ground a planned diagram in context and design. Ground a runtime diagram in the actual entry point and code. For a failure, include available evidence and label unconfirmed steps.
2. Keep one main path with plain labels. Show what crosses important arrows and link key steps to their sources. Distinguish planned, observed, and inferred behavior.
3. Use Mermaid as the portable default. If the workspace has access to Crescer's diagram tooling and it is already available, use its configured DRAW guide for richer exports when useful.
4. Show the diagram in the reply. If asked to save it, keep a Markdown diagram in the experiment folder and generated executable exports under the code root. Link to the design, code, or results for authoritative facts.

Try `DRAW: how the context becomes a notebook design` or `DRAW:explore where this value first differs from what the next function expects`.
