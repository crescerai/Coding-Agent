# Handoff

## Inputs

Current project and experiment context, decision entries, evidence and artifact references, scope of user authorization, and the handoff template.

## Process

Write a fresh snapshot when the user requests a handoff, work pauses with an unfinished task, or a session is being restarted. Verify every claim cited as confirmed and distinguish current assumptions from excluded claims or runs. Keep the audit trail in source records and point to it by ID. Include exact next action, links, code and artifact paths, and retrieval requirements for datasets. If verification is unfinished, identify the reference run, candidate revision, completed checks, and exact next check. Include any authorized job or intermediate artifact needed for resumption.

Link open project gap IDs that affect the next action.

## Outputs

Handoff.md in the active experiment. Use a project-level Handoff.md for work across experiments and link to the individual handoffs. Update the snapshot when the resume point changes.
