# Design

## Inputs

Current experiment context, applicable decisions, relevant code interfaces, and the design template.

## Process

Define the smallest comparison. Reuse existing code where it fits, list only the functions and interfaces the experiment needs, and trace data through config, validation, execution, and evaluation. Specify what outputs establish correctness. If a stage is likely to dominate runtime or make reruns costly, open [Long runs](../../playbooks/long-runs.md) to plan verification and brief the user. Present the plan before implementation and proceed within the authorized scope.

Use [Show me how it works](../../playbooks/show-how-it-works.md) to explain the proposed flow before coding.

## Outputs

DESIGN.md and decision entries for consequential choices.
