# Frame

## Inputs

User's request, project context, relevant prior decisions or results, and scoped wiki sections. Use the project or experiment context template as appropriate.

## Process

Use [When to ask a question](../../CONTEXT.md#when-to-ask-a-question) to resolve missing details. In explore mode, ask what was observed, what the user wants to understand, and what decision the answer enables. In implement mode, ask about the known method, expected behavior, references, and constraints. At either level, distinguish facts, assumptions, and unknowns. Establish the original goal, starting point, and measurable criterion. If the question is still descriptive, identify the observation needed to form a testable claim.

Use [Where are we?](../../playbooks/where-are-we.md) to orient the user at the beginning or when the question materially changes.

If outside evidence could resolve a step, state the specific question and what its answer would change. Open [Research a question](../../playbooks/research-question.md) only when the user explicitly asks for that research.

At project setup, initialize `Projects/<project>/gap-engine/gaps.md` from the [gap register template](../../templates/project/GAPS.md). Give each new experiment its own context directory and index entry. Link gaps and experiments in both directions. Use [Project gap analysis](../../playbooks/gap-analysis.md) to record a material new unknown.

## Outputs

If missing, create the local `Projects/index.md` from the [project index template](../../templates/project/INDEX.md).

Project or experiment CONTEXT.md, the learning map within experiment context, and a project index row. Record framing decisions in DECISIONS.md.

If a consequential assumption arises, create or update [ASSUMPTIONS.md](../../templates/experiment/ASSUMPTIONS.md) at the scope where it applies and link it from context. Use [STEPS.md](../../templates/experiment/STEPS.md) when experiment progress needs a checklist.
