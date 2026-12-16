# Preview for Crescer

**Use when** the user explicitly asks to prepare or review a Crescer summary for an experiment. Use the standard Review stage for experiment conclusions.

1. Use this integration after the Crescer Agent location is configured locally. Read the reviewed results, supporting decisions, and the [summary template](../crescer-summary/templates/SUMMARY.md). Use approved labels from `knowledge/tags.md` in the configured Crescer Agent. Ask the user when a suitable label is missing.
2. Write an experiment-local SUMMARY.md in draft. Include plain language answers supported by valid runs, useful limits, unsuccessful methods backed by valid evidence, and open questions. Use evidence IDs and permitted code-root-relative references. Leave out dataset paths, secrets, invalidated findings, withdrawn claims, and superseded decisions. Cite experiment decisions as `<experiment ID>/<local decision ID>`. Preserve existing IDs. Label proposals and keep company decision confirmation separate.
3. Check the intended audience against `ACCESS.md` in the configured Crescer Agent and the most restricted material supporting the summary. Keep access unset and the summary in draft if the level is unknown. Show the exact draft, revision, project, topics, intended audience, and approval status.
4. Mark the revision reviewed and record the approver only after explicit approval of that version and audience. This workflow prepares a local file. Company-side ingestion and publication are separate.
5. When evidence changes, increment the revision, return the summary to draft, clear approval, and log why in DECISIONS.md. Identify any earlier shared revision that needs withdrawal or replacement. An already shared copy requires a separate correction on the receiving side.

**Output** An experiment-local summary and a preview. An approval applies to the displayed revision.
