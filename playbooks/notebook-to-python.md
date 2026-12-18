# Move a notebook into Python

**Use when:** the user asks to move validated notebook logic into Python scripts or modules, or this transfer is already part of the authorized work. A completed notebook can remain the deliverable.

## Inputs

Verified reference run ID, notebook revision or saved snapshot, evaluation artifacts, and the verification target in DESIGN.md.

## Process

1. Preserve the reference revision, effective config, seed, input identity, and outputs. Identify the behaviors and outputs that support the conclusion. Compare IDs, counts, schemas, and edge cases where they matter. Use exact comparisons for discrete outputs and a justified tolerance for numerical differences. Set the comparison before editing.
2. Extract only the reusable steps. Use a plain function or script first and split modules when that clarifies responsibilities. Remove duplication as part of the transfer. Preserve meaningful validation and the rationale for experiment choices. If a notebook remains useful, keep its visible flow and config cell and call the extracted code from it.
3. Run the new Python entry point using the reference inputs and settings. If the notebook remains a supported entry point, check it from a clean kernel as well. For a costly run, use [Long runs](long-runs.md) to choose the verification scope. Keep the original reference accessible throughout.
4. Compare the Python outputs with the saved notebook evidence. If the comparison fails, fix or revert the extraction. If only part was checked, name the verified scope and leave broader equivalence pending. Keep the notebook as the verified reference while material checks remain pending.
5. If the cleanup exposes a bug or suggests a new method, document it as a separate change. Revisit the experiment design if it changes the hypothesis, comparison, or interpretation.

## Output

Readable Python and an entry in RESULTS.md linking reference and candidate revisions, run IDs, comparison, outcome, and any pending check. Link to the actual Python entry point from DESIGN.md when useful.

## Sources

[pstack refactoring](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/playbooks/refactoring.md), [Karpathy coding guidelines](https://github.com/multica-ai/andrej-karpathy-skills/blob/main/CLAUDE.md), and [Ponytail](https://github.com/dietrichgebert/ponytail/blob/main/skills/ponytail/SKILL.md).
