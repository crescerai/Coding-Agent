# Workspace routing

For project work without local settings, use [Setup](playbooks/setup.md) first, then return to the request. Open the matching playbook below for explicit requests it covers. For other read-only work, inspect the requested sources and answer. For a routine fix, small feature, or local cleanup with a clear outcome, open [Scoped coding](playbooks/scoped-coding.md). Use [Review evidence](playbooks/review-evidence.md) for consequential changes that need focused review. Use the experiment route for notebooks, uncertain method choices, or measured comparisons.

| Request | Playbook |
|---|---|
| Set up this workspace | [Setup](playbooks/setup.md) |
| Scan project gaps or record a material unknown | [Project gap analysis](playbooks/gap-analysis.md) |
| Where are we? | [Where are we?](playbooks/where-are-we.md) |
| How does it work? | [Show me how it works](playbooks/show-how-it-works.md) |
| What did we learn? | [What did we learn?](playbooks/what-did-we-learn.md) |
| Prepare a Crescer summary | [Preview for Crescer](playbooks/preview-for-crescer.md) |
| Prepare for a meeting, rehearse, or grill me for a meeting | [Meeting prep](playbooks/meeting-prep.md) |

1. Locate the project from the user request or the local `Projects/index.md`. For a new project use the [project template](templates/project/CONTEXT.md).
2. Read the project's CONTEXT.md for its goal, starting point, experiment index, and relevant references. Open its gap register for the active question or decision. Use the experiment ID from the task. For a resume, open the matching Handoff.md when present and verify it against the current files. Use the project handoff for work spanning experiments.
3. Read the active experiment's CONTEXT.md. Load individual design, decision, evidence, and wiki sections as the current stage requires. Ask which experiment to use when several are plausible and the choice changes the work.
4. Read only the matching stage contract. Each stage names when to open a playbook and what output to carry forward. Return to the stage affected when new evidence changes the plan.

Playbooks are local Markdown procedures. Load one when the task or stage matches its trigger, then return to the calling stage with its output. Source links record where the guidance came from. External plugins and installed skills are separate.

| Stage | Use when |
|---|---|
| [01 Frame](stages/01-frame/CONTEXT.md) | Set up a project or experiment, clarify the question, or revise first principles |
| [02 Design](stages/02-design/CONTEXT.md) | Translate context into functions, interfaces, flow, and notebook cells |
| [03 Run](stages/03-run/CONTEXT.md) | Implement and execute within the user's authorized scope |
| [04 Review](stages/04-review/CONTEXT.md) | Interpret evidence and decide whether to continue, branch, pause, or scrap |
| [05 Handoff](stages/05-handoff/CONTEXT.md) | Preserve verified state for a new session |

Use [DECISIONS.md template](templates/experiment/DECISIONS.md) for consequential decisions at either level. Project-wide decisions go at project scope. Experiment-local decisions stay with the experiment.
