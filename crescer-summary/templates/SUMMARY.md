---
id: exp-<project>-<NNN>
title: <one line, what was tested>
project: <bhumi | iris | bedrock | company>
subproject: <optional>
topics: [<one to three approved tags>]
parent: <experiment ID, or empty>
status: draft
revision: 1
disposition: <continue | branch | pause | scrap | supersede>
owner: <person>
approved_by:
access: <approved audience level, or empty while unresolved>
updated: <YYYY-MM-DD>
---

# <Title>

## In short
<Two or three plain sentences: the question, what was found, what happens next.>

## Answers
| Question | Answer | How sure | Evidence |
|---|---|---|---|
| <question from CONTEXT.md> | <result with number, unit and baseline> | supported / weak / not answered | <run ID> |

## Decisions
| ID | Decision | Why | Decided by | Revisit if |
|---|---|---|---|---|
| <experiment ID>/<local decision ID> | | | | |

## Methods
| Method | Used for | Outcome | Limits | Code |
|---|---|---|---|---|
| <name> | <problem it addresses> | worked / did not work / unclear | <where it should not be applied> | <path from code root> @ <revision> |

## Paths
- Code and notebook: <path from code root> @ <revision>
- Results and artifacts: <path from code root>
- Dataset: <name, version, schema>. Never its location.

## Still open
- <question not answered, or "none">
