# Run

## Inputs

Current design, context criteria, applicable decisions, code-root mapping, and user-supplied dataset location if needed.

## Process

For materially costly runs, use [Long runs](../../playbooks/long-runs.md) before launching if runtime and verification scope still need to be communicated or have changed. Implement a Jupyter notebook in the experiment's execution folder from [PATH.md](../../PATH.md). Give generated outputs their own directory per run. Use one config cell for inputs and tunables and Markdown for each meaningful stage. Request ephemeral dataset paths at runtime where needed. Validate config and inputs. Run from a clean kernel top to bottom and capture reproducibility metadata and outputs with a stable run ID. Label the execution scope when using a subset or replaying from an intermediate artifact. Preserve the revision or snapshot and artifacts that produced the recorded result. Use the designated environment for server execution. If a design assumption fails, return to framing or design before interpreting the run.

## Outputs

Notebook and artifacts under code-root. Start RESULTS.md before execution and record actual run status, evidence and blockers afterward.
