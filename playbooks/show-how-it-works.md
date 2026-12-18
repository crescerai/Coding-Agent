# Show me how it works

**Use when** the user asks how the context was written, how the proposed or actual code fits together, or where a failure appears.

- **Context to design:** Show which user goal, assumption, or success criterion led to each important choice. Link to the context and design sections. Mark what came from the user and what the agent inferred.
- **Design to execution:** Trace one small input through the planned or actual functions. Show the entry point, execution order, input and output at each step, and the role of any class or interface. Label planned skeletons and imagined examples.
- **Finding a bug:** Trace the actual code and use available errors, logs, or outputs to compare expected and observed values. Point to the first boundary where they differ, with the function and file location. Distinguish where the error surfaced from a possible upstream cause. When the evidence only narrows the search, name the suspect boundary and the smallest confirming check.

Use a short sequence or table in the reply. Link to existing design, code, and evidence. A walkthrough can use what is already available. If confirming a failure requires execution, say what needs to run and use the normal route within authorized scope. An explicit `DRAW:` request follows the [DRAW guide](../DIAGRAM_GUIDE.md).
