# Set up this workspace

**Use when** the user says “Set up this workspace” or requests project work before local settings exist. A general question or read-only inspection can be answered directly.

Read [the local settings template](../templates/workspace/SETUP.md) and [path rules](../PATH.md). Ask only for the information the user has not already supplied. Offer defaults and use short, plain questions.

1. How should the agent address you, if you have a preference? How much explanation helps you follow the work?
2. Where should code and notebooks live? Offer the ignored `work/` folder in this checkout, or use a separate code root the user supplies.
3. What should the first project achieve, and what do we already know? If the user has a first experiment, capture its question and what result would help them decide.
4. Do they have an existing wiki, environment rules, or company integration they want to use? This is optional. Record only locations they provide or that are already confirmed for this workspace.

After the user answers, create `.local/SETUP.md` with the chosen settings. Record each setting once. Use [Frame](../stages/01-frame/CONTEXT.md) to create the first project context and gap register when a project is known. Create an experiment context when the question is known. Create its code folder when needed for implementation. Use the same stable slugs in both locations. Setup does not launch experiments.
