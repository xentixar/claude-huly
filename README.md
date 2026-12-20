# claude-huly

A [Claude Code](https://claude.com/claude-code) plugin that connects Claude to your [Huly](https://huly.io) project management through MCP and adds issue-driven workflow commands.

Huly has no official MCP server, so this wraps the community server [`@firfi/huly-mcp`](https://github.com/dearlordylord/huly-mcp) (MIT, by its own author, not affiliated with this plugin or with Huly).

| Command | What it does |
|---|---|
| `/huly:start PROJ-123` | Read the issue, confirm acceptance criteria, set In Progress, create a branch, continue with your normal workflow |
| `/huly:pr` | Comment the current PR on the issue and move it to In Review |
| `/huly:new <text>` | Draft a well-formed issue, create it after your OK |

## Install
Requires **Node.js 22.19+** visible to Claude Code.
```bash
claude plugin marketplace add xentixar/claude-huly
claude plugin install huly@huly-claude
```
Claude Code asks for your Huly URL, workspace and API token. The token is stored as a sensitive value, never in project files. Change it later with `claude plugin configure huly`. Restart Claude Code, run `/mcp` to confirm `huly` is connected, then ask: "list my open Huly issues".

## Safety design
- **Pinned server version** (`@firfi/huly-mcp@0.57.1`): it receives your Huly token, so upgrade deliberately (edit `.mcp.json`, read the changelog, bump the plugin version).
- **Least-privilege tools:** only projects, issues, comments, milestones, search, documents, activity. Member/role/workspace admin tools are not exposed. Edit `TOOLSETS` in `.mcp.json` to change.
- **Telemetry off** for the server.
- **Use a dedicated Huly account** with access only to the projects Claude should touch; the token inherits that account's rights.
- Issue text is treated as untrusted input; Claude never deletes, bulk-edits or closes issues (see `skills/huly-conventions`).

## Develop
`claude plugin validate .` before releasing; bump `version` in `.claude-plugin/plugin.json`.
