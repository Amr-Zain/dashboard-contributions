# Dashboard Contributions

Use the same [Agent Skill](skills/dashboard-contributions/SKILL.md) in Codex,
Claude Code, and Google Antigravity to create, edit, or review dashboard CRUDs,
forms, tables, detail views, and workflows. It follows the conventions of the
project you open.

## Agent instructions and guides

Open [SKILL.md](skills/dashboard-contributions/SKILL.md) to see the workflow
the agent follows. It traces the current route, chooses a working pattern,
implements or reviews the requested change, and verifies the outcome. The
clients use the same instructions and load the relevant reference for the task.

| Guide                                                                                             | What it covers                                                                                           |
| ------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| [CRUD and routes](skills/dashboard-contributions/references/crud-and-routes.md)                   | Find the responsible module, add a resource, and edit an existing operation.                             |
| [Forms and fields](skills/dashboard-contributions/references/forms-and-fields.md)                 | Choose controls, layouts, option sources, validation, uploads, and edit behavior.                        |
| [Tables and detail views](skills/dashboard-contributions/references/tables-and-detail-views.md)   | Choose columns, filter and sort scope, inspectors, detail routes, and workflow pages.                    |
| [Actions and workflows](skills/dashboard-contributions/references/actions-and-workflows.md)       | Choose and wire commands, forms, confirmations, bulk operations, and state transitions.                  |
| [Dashboard overviews](skills/dashboard-contributions/references/dashboard-overviews.md)           | Build summary pages and follow one feature from the overview through list, edit, detail, and approval.   |
| [Dashboard verification](skills/dashboard-contributions/references/verification.md)               | Prove the API contract with curl before building the UI, then verify browser CRUD flows, RTL, and icons. |
| [Review and documentation](skills/dashboard-contributions/references/review-and-documentation.md) | Trace current app usage, evaluate UX and code, and document with evidence.                               |

[agents/openai.yaml](skills/dashboard-contributions/agents/openai.yaml) supplies
the Codex display name and example prompt. The agent workflow is in
[SKILL.md](skills/dashboard-contributions/SKILL.md).

## Install

You need access to this private GitHub repository.

### Codex

Enter this in Codex:

```text
$skill-installer install https://github.com/Amr-Zain/dashboard-contributions/tree/main/skills/dashboard-contributions
```

Then use `$dashboard-contributions`. If it does not appear, restart Codex.
[Codex skills documentation](https://learn.chatgpt.com/docs/build-skills)

### Claude Code and Google Antigravity

Clone the repository once. Run the copy commands for the clients you use:

```sh
git clone https://github.com/Amr-Zain/dashboard-contributions.git
cd dashboard-contributions

# Claude Code
mkdir -p "$HOME/.claude/skills"
cp -R skills/dashboard-contributions "$HOME/.claude/skills/"

# Google Antigravity
mkdir -p "$HOME/.gemini/config/skills"
cp -R skills/dashboard-contributions "$HOME/.gemini/config/skills/"
```

- **Claude Code** — start a session in your dashboard project and enter
  `/dashboard-contributions` followed by your task.
  [Claude Code skills documentation](https://code.claude.com/docs/en/skills)
- **Antigravity App and CLI** — use `/dashboard-contributions` with your task.
  In the standalone IDE, check **Customizations** and ask the agent to use
  `dashboard-contributions` in your prompt.
  [Antigravity skills documentation](https://antigravity.google/docs/skills)

To update these copies, pull the latest changes in the clone and run the same
copy commands again. For an existing Codex install, copy the updated skill folder
into the same skills directory where you installed it. Copy the full folder so
the references travel with `SKILL.md`.

### Claude on the web

Download [dashboard-contributions.zip](https://github.com/Amr-Zain/dashboard-contributions/releases/latest/download/dashboard-contributions.zip)
and upload it under **Customize → Skills → Upload a skill**. Enable the skill
and ask Claude to use it in your prompt.
[Claude skills documentation](https://support.claude.com/en/articles/12512180-use-skills-in-claude)

## Use it in a project

Try a specific task like “Use dashboard-contributions to add a status filter
to this dashboard list.” The skill traces the existing screen, chooses a
compatible pattern, and checks the affected route, data, and permissions.

For a project-scoped install, copy the skill folder to `.agents/skills/`
for Codex and Antigravity, or `.claude/skills/` for Claude Code, from the
project root. [Codex](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills),
[Claude Code](https://code.claude.com/docs/en/skills), and
[Antigravity](https://antigravity.google/docs/skills) document these locations.
