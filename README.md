# Dashboard Contributions

Use this Codex skill to create, edit, and review dashboard CRUDs, forms, tables,
detail views, and workflow pages. It follows the conventions and working examples
of the project you open in Codex.

## Install in Codex

In Codex, run:

```text
$skill-installer install https://github.com/Amr-Zain/dashboard-contributions/tree/main/skills/dashboard-contributions
```

For a private repository, install using an account with repository access. If
the skill does not appear after installation, restart Codex.

## Use it in a project

```text
Use $dashboard-contributions to add a status filter to this dashboard list.
```

The skill traces the existing screen, chooses a compatible pattern, and checks
the affected route, data and permissions. The [skill instructions](skills/dashboard-contributions/SKILL.md)
describe the workflow. The [optional agent metadata](skills/dashboard-contributions/agents/openai.yaml)
defines its display name and starter prompt.
