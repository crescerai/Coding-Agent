# Workspace paths

Use [Setup](playbooks/setup.md) to record the user's code root and optional references in `.local/SETUP.md`. Resolve a relative code root from this workspace. The default is the ignored `work/` folder. A user may choose an external code root. Confirm the mapping when switching hosts.

| Role | Folder |
|---|---|
| Project context, index and gap register | `Projects/<project>/` |
| Feature context, design, steps and handoff when needed | `Projects/<project>/features/<feature-id>/` |
| Experiment context, design, decisions, results and handoff | `Projects/<project>/experiments/<experiment-id>/` |
| Experiment notebook and executable files | `<code-root>/<project>/experiments/<experiment-id>/` |
| Generated run artifacts | `<code-root>/<project>/experiments/<experiment-id>/runs/<run-id>/` |
| Shared code, where needed | `<code-root>/<project>/` outside individual experiment folders |

Match project and experiment IDs across both locations. Create experiment folders individually. A child gets a sibling folder and a parent link in context. A rerun gets its own run folder within the same experiment. Use code-root-relative references in Markdown.

Use the optional wiki and environment rules configured for this workspace. Ask for the dataset location when a task needs access. Refer to inputs by identity, version, and schema in saved records.
