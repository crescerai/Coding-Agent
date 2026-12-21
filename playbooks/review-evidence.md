# Review evidence

**Use when:** A consequential conclusion or code change merits a focused verification pass, or extracted Python is being considered as the verified implementation.

## Inputs

Expected behavior or experiment criteria, relevant diff or revision, checks, and actual run artifacts.

## Process

1. Identify what a reader must be able to verify about the outcome.
2. Trace each material claim to an observed check or artifact. For code, use the normal entry point where practical. For experiments, confirm run identity, inputs, comparison scope, and whether the checked outputs support the claim.
3. Look for foreseeable regressions or misleading evidence, especially matching headline metrics that hide different rows, failed cases, or input handling. Use existing targeted checks when sufficient.
4. Mark a claim as verified, partially checked, or pending. Resolve a failed check or state what would settle it. Report only the evidence relevant to the task.

## Output

A short verification record with the revision or run ID, check, outcome, scope, and remaining gaps. Use RESULTS.md for experiments. For a feature, link the check from the relevant step in STEPS.md. For other code changes use the task response or existing review record.

## Source

[gstack review and evidence practices](https://github.com/garrytan/gstack).
