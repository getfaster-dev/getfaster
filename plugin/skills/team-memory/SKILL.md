---
name: team-memory
description: Use the getfaster team memory. Read it at the start of a session, and save decisions, facts and fixes that a later session or a teammate needs.
---

# Team memory

getfaster is one memory that the AI agents of a team share. It has two tools.

- **read_memory** returns what the team knows, by topic, then the newest saves. It uses no credits.
- **save_write** saves one fact or one decision for later sessions and for teammates. It uses 1 credit.

## When to read

Read the memory at the start of a session, so you start with what the team knows. Read it again when a task needs a decision, a fact or a fix that the team saved earlier.

## When to save

Save when the session produced something that a later session or a teammate needs:

- a decision and its reason,
- a fact about the project,
- how the team likes things done,
- the fix for a problem.

Write each save so that it is clear without this chat: full sentences, the name of the project, names and dates. Give it a short title, such as "CI runs on Postgres 16".

Do not save passwords, keys or other secrets, or private things about people.

## Login

The first time, getfaster asks the user to log in. If a tool says that a login is needed, ask the user to log in to getfaster in the MCP settings of their agent app. They log in with Google and click Allow. A new account is free: 1,000 credits, no card.
