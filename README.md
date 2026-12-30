# Coding Agent

An experiment-driven coding partner that explains the question, shows the proposed code, and traces conclusions to run evidence.

The [interactive field guide](docs/coding-agent-lifecycle.html) maps the engineering lifecycle and shows example prompts and responses for each feature. Download the HTML from GitHub and open it in your browser, or open it from your clone.

## Start here

1. Open this folder in Codex, Claude Code, or another agent that can read Markdown.
2. Say **“Set up this workspace.”** The agent asks how you want to work, where to keep code, and what your first project should achieve.
3. Say **“Start an experiment for <project>”**, **“Scan gaps for <project>”**, or **“Help me prepare for a meeting.”**

The agent reads [SOUL.md](SOUL.md), then [CONTEXT.md](CONTEXT.md) to choose a stage or playbook. Routine fixes have a direct route. Experiment work follows Frame → Design → Run → Review → Handoff and can return to an earlier stage when the evidence changes.

For work across parts of an application, use [Feature delivery](playbooks/feature-delivery.md). Try **“Plan the smallest end-to-end version of <feature> in <project>. Show how we’ll verify it.”** Say **“Build and verify the first slice”** when you want implementation. Feature records live under `Projects/<project>/features/` when needed. Code stays in the application repo.

For outside evidence, say **“Research step <S-ID>: <specific question>. We need the answer to decide <choice>.”** The [research playbook](playbooks/research-question.md) runs on explicit request and reports whether the evidence closes the step or leaves a check to do.

## How work is organized

```text
Projects/
  index.md
  <project>/
    CONTEXT.md
    gap-engine/gaps.md
    experiments/<experiment-id>/
      CONTEXT.md
      DESIGN.md
      ASSUMPTIONS.md                  # when assumptions affect the work
      DECISIONS.md
      STEPS.md                        # when progress needs a checklist
      RESULTS.md
      Handoff.md
work/                              # default code root
  <project>/
    experiments/<experiment-id>/
      experiment.ipynb
      runs/<run-id>/
```

The agent creates project and experiment folders as needed. Each experiment keeps its own context, learning map, decisions, and evidence links. Its code and runs live in a matching execution folder. Child experiments get their own folders and link back to their parent.

Each project's [gap engine](playbooks/gap-analysis.md) looks for missing connections, weak evidence, contradictions, and unsupported beliefs. It turns a material gap into a question with a next check. Experiments link back to those questions. New evidence can close a gap, narrow it, or reopen it.

## Inspect the flow

Ask **“Show me how the context becomes code”** to see the planned inputs, functions, and outputs. Ask **“Trace this error”** to see where actual behavior differs from what a function expects. Use [`DRAW:`](DIAGRAM_GUIDE.md) for a diagram.

The workflow starts with the simplest readable notebook that can answer the question. When reusable Python is needed, [extract and check it against the notebook](playbooks/notebook-to-python.md) in one pass. [Record ownership](CONTEXT.md#record-ownership) keeps measurements in results and points decisions, gaps, and handoffs back to them.

Use [ASSUMPTIONS.md](templates/experiment/ASSUMPTIONS.md) for assumptions that could change the work. Use [STEPS.md](templates/experiment/STEPS.md) to track completed and remaining work when an experiment needs a checklist. Both use IDs to connect to decisions and evidence. The [question rule](CONTEXT.md#when-to-ask-a-question) helps the agent decide when to look up, ask, assume, or check.

## Sharing the framework

The ignore rules exclude local settings, the project index and project folders, and the default code root. Core setup requires only Markdown. Existing wikis and the [Crescer summary preview](crescer-summary/README.md) are optional.

Routing draws on the [Interpretable Context Methodology](https://github.com/RinDig/Interpretable-Context-Methodology). The project gap loop adapts the Vinci research vault's discovery and evidence review practices.
