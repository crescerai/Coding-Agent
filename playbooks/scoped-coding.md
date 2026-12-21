# Scoped coding

**Use when:** A fix, small feature, or local cleanup has a clear outcome and needs no experiment.

## Inputs

The request, applicable repository instructions, the affected entry point and callers, and existing checks.

## Process

1. Trace the affected path. For an assumption that would change expected behavior, use [When to ask a question](../CONTEXT.md#when-to-ask-a-question) before editing.
2. Name the expected outcome and the smallest check that can demonstrate it. For a bug, reproduce the symptom first when practical.
3. Reuse an existing helper, standard library feature, or established pattern. Add an abstraction when it makes a real boundary clearer. Preserve unrelated code and comments.
4. Run the relevant check within scope. Match effort to the change and keep the explanation short.

If the task needs a measured comparison, uncertain method choice, or repeated performance trials, return to workspace routing and use the experiment stages.

If it needs a working flow across components and several coordinated changes, use [Feature delivery](feature-delivery.md).

## Output

The scoped change and a report of the checks performed and any material gaps. A brief plan can live in the conversation.

## Sources

[Karpathy coding guidelines](https://github.com/multica-ai/andrej-karpathy-skills/blob/main/CLAUDE.md) and [Ponytail](https://github.com/dietrichgebert/ponytail/blob/main/skills/ponytail/SKILL.md).
