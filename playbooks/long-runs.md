# Long runs

**Use when:** A full experiment or verification run would take materially longer, cost materially more, or need resources that are hard to obtain.

## Inputs

Design, expected workload, available timing evidence, affected stages, and relevant authorization.

## Process

1. Before launching, tell the user which stage drives runtime, what the estimate is based on, and what a cheaper check would establish. Use a range when justified. Say when timing is unknown.
2. Choose a check suited to the question. A representative small input can exercise the full flow. A saved intermediate can verify downstream changes if its upstream code, input identity, config, and relevant environment match. Check those dependencies before reuse and regenerate the artifact when one changes. Give the rerun its own run ID and reference the source run.
3. Offer a buffer when it would save meaningful time. Prefer a saved intermediate for repeated downstream checks. Use a separate environment when dependencies need isolation, or a persistent session when a job needs to outlive the chat. Set these up only when requested or authorized. A provisional answer should say which run or subset supports it and what remains open.
4. Run within the authorized scope. Record which stages and inputs were exercised. A subset or downstream replay can support its stated scope. Full equivalence remains pending when the affected path needs a full run and has yet to be verified.
5. For iterations aimed at improving performance, measure against a fixed representative workload. Change one thing at a time and check that the original correctness criteria still hold. Treat this as an experiment when the goal is a measurable improvement.

## Output

The planned or observed runtime, reason for the chosen verification scope, reusable artifact or job references if applicable, and the next check in RESULTS.md or Handoff.md.

## Source

[pstack performance iteration](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/playbooks/hillclimb.md).
