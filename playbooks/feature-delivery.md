# Feature delivery

**Use when:** The user wants a working feature that crosses components or needs several pieces to come together, such as a screen, an API, and stored data. Use [Scoped coding](scoped-coding.md) for a small, well-bounded change. Use the [experiment route](../CONTEXT.md) for a question that needs measured evidence.

## Understand and scope

Read the relevant project context, repository instructions, entry points, callers, and checks. Write the user outcome, current behavior, smallest useful scope, exclusions, and observable acceptance criteria in CONTEXT.md. Use [the question rule](../CONTEXT.md#when-to-ask-a-question) when ambiguity matters.

Record consequential assumptions and choices in [ASSUMPTIONS.md](../templates/experiment/ASSUMPTIONS.md) and [DECISIONS.md](../templates/experiment/DECISIONS.md) when needed. If feasibility is uncertain, use [Frame](../stages/01-frame/CONTEXT.md) to define the smallest test that could change the plan. Link its experiment and evidence from the feature, then return to the affected step once the result is available. Work on independent steps while a question is open.

## Design the first usable slice

When the user explicitly asks to research a specific dependency or assumption, use [Research a question](research-question.md) and link the answer to the affected step.

Pick one real user action that can work end to end. Trace it from its entry point to the visible result. In DESIGN.md, name the affected boundaries and what passes between them. Include data ownership, permission checks, failure behavior, or migration needs where they affect the slice. Reuse the existing stack and conventions. For a new codebase, establish the minimum setup and check command needed to build and verify the first slice.

Use [STEPS.md](../templates/experiment/STEPS.md) to give each slice a completion check and link dependencies, assumptions, and decisions. Present the plan before implementation. Make material choices visible and follow the authorized scope.

## Build and verify

1. Implement the smallest readable slice through the application's normal entry point. Reuse existing interfaces where they fit. Add subsequent slices after the first one works.
2. Verify each slice as you go. Check its acceptance criteria, the boundaries it crosses, and relevant failure or regression cases. For example, a task list backed by stored records may need checks for repeated submissions, access rules, and persistence errors. Choose checks that can change the delivery decision.
3. Use [Review evidence](review-evidence.md) to inspect the diff and connect each completion claim to a check in the environment actually used. Mark a step done when its completion condition is met. Record blocked or unverified checks and any target environment still pending.

## Records and delivery

Use `Projects/<project>/features/<feature-id>/` for local feature records when the project needs them. Keep the scope in CONTEXT.md, interface and flow in DESIGN.md, and progress and verification links in STEPS.md. Use existing records when they already own that information. Code and tests belong in the application repo. Put measured experiment results in the linked experiment's RESULTS.md.

Report the behavior delivered, evidence, and remaining work. If work pauses, use [Handoff](../stages/05-handoff/CONTEXT.md) with feature scope and link the next step by ID. Commit, open a pull request, or deploy when the task includes that work. Use the application's release procedures for a deployment.
