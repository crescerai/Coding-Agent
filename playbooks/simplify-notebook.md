# Simplify a notebook

**Use when:** Review has established a valid reference run and the notebook has a concrete readability problem.

## Inputs

Verified reference run ID, notebook revision or saved snapshot, evaluation artifacts, and the verification target in DESIGN.md.

## Process

1. Preserve the reference revision, effective config, seed, input identity, and outputs. Identify the behaviors and outputs that support the conclusion. Compare IDs, counts, schemas, and edge cases where they matter. Use exact comparisons for discrete outputs and a justified tolerance for numerical differences. Set the comparison before editing.
2. Make small changes that reduce the work of reading the notebook. Remove duplication, unnecessary wrappers, or confusing execution order. Preserve explanations of scientific choices and meaningful validation. Keep the config cell and visible flow. Stop when the notebook reads clearly.
3. For a cheap run, rerun from a clean kernel using the reference inputs and settings. For a costly run, use [Long runs](long-runs.md) to choose the verification scope. Keep the original reference accessible throughout.
4. Compare the outputs and review the change. If the comparison fails, fix or revert the cleanup. If only part of the notebook was checked, identify the verified scope and leave full equivalence pending. Keep the reference version as the verified deliverable while material checks remain pending.
5. If the cleanup exposes a bug or suggests a new method, document it as a separate change. Revisit the experiment design if it changes the hypothesis, comparison, or interpretation.

## Output

A readable candidate and an entry in RESULTS.md linking reference and candidate revisions, run IDs, comparison, outcome, and any pending check.

## Sources

[pstack refactoring](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/playbooks/refactoring.md), [Karpathy coding guidelines](https://github.com/multica-ai/andrej-karpathy-skills/blob/main/CLAUDE.md), and [Ponytail](https://github.com/dietrichgebert/ponytail/blob/main/skills/ponytail/SKILL.md).
