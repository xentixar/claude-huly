---
description: Link the current PR to its Huly issue and move it to In Review
argument-hint: [Huly issue ID, default: taken from branch name]
---
1. Determine the issue ID from $ARGUMENTS or the current branch name. Find the open PR for this branch with `gh pr view`; if none exists, stop and tell me.
2. `get_issue` to confirm it exists and is the right one.
3. `add_comment` on the issue with the PR title, URL and a 2 to 3 line summary of what changed and how it was tested. No secrets or client data.
4. Set the status to In Review with `update_issue`. Do not close the issue.
5. Report what you changed in Huly.
