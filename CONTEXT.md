# Workspace routing

For project work without local settings, use [Setup](playbooks/setup.md) first, then return to the request. Open the matching playbook below for explicit requests it covers. For other read-only work, inspect the requested sources and answer. For a routine fix, small feature, or local cleanup with a clear outcome, open [Scoped coding](playbooks/scoped-coding.md). Use [Feature delivery](playbooks/feature-delivery.md) for work that needs a usable flow across components or several coordinated slices. Use [Review evidence](playbooks/review-evidence.md) for consequential changes that need focused review. Use the experiment route for notebooks, uncertain method choices, or measured comparisons.

| Request | Playbook |
|---|---|
| Set up this workspace | [Setup](playbooks/setup.md) |
| Plan or deliver an application feature across components | [Feature delivery](playbooks/feature-delivery.md) |
| Explicitly research a specific question or study a source for a named step | [Research a question](playbooks/research-question.md) |
| Scan project gaps or record a material unknown | [Project gap analysis](playbooks/gap-analysis.md) |
| Where are we? | [Where are we?](playbooks/where-are-we.md) |
| Show how the context was written, trace the flow, or explain where a bug appears | [Show me how it works](playbooks/show-how-it-works.md) |
| Message starts with `DRAW:`, `DRAW:explore`, or `DRAW:present` | [DRAW guide](DIAGRAM_GUIDE.md) |
| Move a notebook into Python scripts or modules | [Move a notebook into Python](playbooks/notebook-to-python.md) |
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

## When to ask a question

1. **Check the closest source.** Read the request and the most relevant context, code, or result. Stop searching once you know the answer or know who or what can resolve it.
2. **Name what would change.** If plausible answers would change the goal, acceptance criteria, input choice, scope, or cost of rework, ask one focused question when the user can resolve it. Say what it affects. A short question is worth asking when it saves a longer detour or prevents an expensive run.
3. **Use a reversible default for small choices.** If the choice is easy to undo and leaves the outcome and verification intact, proceed. State the assumption when it influences the work and log it if it becomes consequential.
4. **Use evidence for factual unknowns.** If a claim needs measurement, mark it unverified and identify the smallest useful check. Follow the normal run route when authorized. If a user answer is needed, pause only the dependent work. Follow dataset, server, and authorization rules whenever they apply.

## Record ownership

Give each fact one authoritative home. Link to a section, run ID, decision ID, or code location when another file needs that fact.

| Record | Owns |
|---|---|
| Project, feature, or experiment `CONTEXT.md` | Goals, open questions, and planned criteria at that scope. Link to applicable assumptions and evidence. |
| `DESIGN.md` | Planned functions, contracts, execution order, and verification approach. Link to code for implemented behavior. |
| [`ASSUMPTIONS.md`](templates/experiment/ASSUMPTIONS.md) | Consequential assumptions, who supplied them, sources, rationale, verification status, and related decisions. |
| `RESULTS.md` | Measured values, run provenance, interpretation, and validity. Link to saved artifacts or metadata for raw details. |
| `DECISIONS.md` | What was chosen, by whom, why, and when to revisit it. Link to the supporting result. |
| [`STEPS.md`](templates/experiment/STEPS.md) | Progress and completion checks for meaningful feature or experiment steps. Link to assumptions, decisions, and evidence. |
| `gap-engine/gaps.md` | Unanswered questions, closure scope, and the next useful check. Link to evidence and decisions. |
| Index | Navigation. Link to the context or decision that owns current status and disposition. |
| `Handoff.md` | Resume point and session-specific instructions. Link to the current step and blockers if tracked in STEPS.md. |

Correct a fact at its source first. Then revisit only dependent assumptions, conclusions, decisions, steps, gap statuses, or resume instructions that the correction changes. Keep chat explanations and approved external summaries traceable to their sources. Treat those summaries as dated snapshots and review a new revision when the source changes.
