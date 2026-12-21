# Research a question

**Use when:** The user explicitly asks for research or asks you to study a named paper, article, or document for a specific purpose. An open gap, an uncertain design, or a link shared without a request can suggest a research question. Start the research when the user directs you to do it.

## Tie the question to work

Identify the feature or experiment step and what the answer would let the user decide or do. Use the existing S-ID and completion condition in STEPS.md when available. For a small task without a checklist, name the step and completion condition in the reply or active context. If the topic or decision is too broad to tell when to stop, ask one focused question using [the question rule](../CONTEXT.md#when-to-ask-a-question).

## Read just enough

1. Check existing project references and configured Work Engine source notes for the exact question. Open the original source as needed to verify the claim. If the user requested a search, seek the smallest set of directly relevant sources that can settle the question. Keep to the named topic, inputs, and scope.
2. Record what each relevant source actually establishes. Include the title and link or identifier, the useful section, the conditions behind the result, and any limit that affects the decision. Use official documentation for documented behavior and original studies for measured claims where available. Use blog posts as leads or practitioner evidence and label them accordingly. Resolve material disagreements by comparing versions, methods, and conditions. Say when a claim could not be checked against the original.
3. Stop when the evidence meets the step's completion condition or identifies the blocker and the smallest next check. A narrow question can end with one decisive source.

## File the finding and update the step

- **Source record:** Link to an existing Work Engine source note or reference when available. If filing into the configured Work Engine, follow its Raw Ingest Protocol for saved papers and articles, or its external-reference procedure for URL-only lookups. Preserve the original source and discuss takeaways before filing saved papers as required there. In a standalone workspace, put a short source note in the active context with the citation, finding, and limit. Link back to that note from other records.
- **Step outcome:** Report **answered**, **ruled out**, or **unresolved**, with the evidence and what happens next. Mark the tracked step done only if its own completion condition is met. If the requested reading is complete but a local validation is still needed, link that next check and leave the dependent step open.
- **Engineering follow-through:** Link the source from ASSUMPTIONS.md when its applicability to our setup is unverified. Link it from DECISIONS.md when it supports a choice. If a local measurement is needed, propose the smallest experiment and use the normal experiment route for authorized execution. Keep external findings distinct from our measured RESULTS.md.

**Example:** “Research step S-002. Check the official API docs to see whether the same request can safely be retried. Stop when we know whether we need our own duplicate protection.”
