# Design

## Inputs

Current experiment context, applicable decisions, relevant code interfaces, and the design template.

## Process

Define the smallest comparison. Reuse existing code where it fits, list only the functions and interfaces the experiment needs, and trace data through config, validation, execution, and evaluation. Specify what outputs establish correctness. If a stage is likely to dominate runtime or make reruns costly, open [Long runs](../../playbooks/long-runs.md) to plan verification and brief the user. Present the plan before implementation and proceed within the authorized scope.

Before coding, show how the goal and assumptions in CONTEXT.md lead to the proposed functions. Show the skeleton and mark each important step's input and output. Start with plain functions and add a class or abstract interface when shared behavior or state requires it. On request, use [Show me how it works](../../playbooks/show-how-it-works.md) to walk through the reasoning or trace a specific value. A `DRAW:` request uses the [DRAW guide](../../DIAGRAM_GUIDE.md).

## Outputs

DESIGN.md. Record consequential decisions in DECISIONS.md and link to those entries from the design.
