---
description: Start work on a Huly issue (read it, confirm criteria, set In Progress, create branch)
argument-hint: <Huly issue ID, e.g. PROJ-123>
---
Start work on Huly issue $ARGUMENTS. Follow the `huly-conventions` skill.
1. `get_issue` for $ARGUMENTS. Summarize title, description and acceptance criteria. Read its comments (`list_comments`) for decisions.
2. If acceptance criteria are missing or unclear, ask me before anything else.
3. Show me the planned status change (-> In Progress) and assignee (me); then apply it with `update_issue`.
4. Find the base branch from the repo's `AGENTS.md`/`CLAUDE.md`/`CONTRIBUTING.md` (ask me if none says; default `main`) and create `feat|fix|chore/<ID>-<slug>` from a fresh pull of it.
5. Continue with the repo's normal workflow: plan first, tests first, small steps, run the checks. Use any project commands/agents that exist.
