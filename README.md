# Dashboard Contributions

Reusable Agent Skills for Codex, Claude Code, and Google Antigravity.
Choose the version that matches your dashboard base. Both skills are shipped
in this repository and can be installed alongside each other.

| Skill                                                                          | Use for                                                                                           | Version               |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------- | --------------------- |
| [dashboard-contributions-loopo](skills/dashboard-contributions-loopo/SKILL.md) | App Starter's Loopo UI, schema CRUD/workspaces, filters, forms, repeaters, details, and analytics | New in v2.0.0         |
| [dashboard-contributions](skills/dashboard-contributions/SKILL.md)             | Original generic dashboard workflow and older bases                                               | Unchanged from v1.3.0 |

The Loopo skill was checked against `Amr-Zain/app-starter` branch
`feat/loopo-ui-migration` at commit `a00f47b`. It guides extensions of that
base; installing it does not migrate application code. The previous skill,
[v1.3.0 tag](https://github.com/Amr-Zain/dashboard-contributions/tree/v1.3.0),
and previous release archive remain available.

## What v2 covers

- Package ownership, capability adapters, metadata/catalog registration, app
  host differences, JSON-safe definitions, and typed registry extensions.
- Projects as the standard list composition: integrated status tabs, search,
  faceted filters, shared date calendars, numeric range sliders with Apply,
  popover switches, removable badges, reset, cards, selection, and inspectors.
- Loopo form presentations, independent split columns, section navigation,
  contextual overlays, shared dates, nested objects, and cards/compact repeaters
  with reorder, duplicate, collapse, remove/undo, and item limits.
- Resource detail controllers/layouts, stable tabs, nested collections, copyable
  identifiers, authorized actions, analytics, and pure-SVG Loopo charts.
- React 19 composition, existing primitives and blocks, `--fu-*` tokens,
  meaningful icons, EN/AR, RTL, loading stability, and relevant verification.
- Patterns from the BRD administration demo: local lists with linked URL
  scopes and related-record sheets, record overview pages that show each fact
  once, forms built in TS with codecs and drafts, guarded actions with reasons
  and evidence, workflow pages (review inbox, stage board, finance, settings),
  and honest overview and analytics figures.
- Current forms engine behavior: one check before every save, action
  permissions, upload ordering, date pairs, and a single draft lifecycle.

The entrypoint loads only task-relevant references. All clients use the same
skill instructions; `agents/openai.yaml` adds Codex UI metadata. No API keys,
MCP configuration, provider-specific tools, or mandatory companion skills are
required to read the guidance.

## Install

You need repository access. Clone a pinned release for reproducible installs:

```sh
git clone --branch v2.0.0 git@github.com:Amr-Zain/dashboard-contributions.git
cd dashboard-contributions
```

Copy the complete skill folder, including references. Use one destination per
client/scope to avoid duplicate discovery. These commands install the new name
and leave an existing `dashboard-contributions` install alone.

### Codex

Ask the skill installer:

```text
$skill-installer install https://github.com/Amr-Zain/dashboard-contributions/tree/v2.0.0/skills/dashboard-contributions-loopo
```

Or install manually to a supported personal skills directory:

```sh
mkdir -p "$HOME/.agents/skills"
cp -R skills/dashboard-contributions-loopo "$HOME/.agents/skills/"
```

Use `$dashboard-contributions-loopo` followed by the task. For a repository
install, copy it to `<project>/.agents/skills/`. For Codex surfaces that do not
load standalone local skills, use that surface's supported skill/plugin import
mechanism; copying local files does not install into a remote account.
[Codex skill discovery](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills).

### Claude Code

```sh
mkdir -p "$HOME/.claude/skills"
cp -R skills/dashboard-contributions-loopo "$HOME/.claude/skills/"
```

Use `/dashboard-contributions-loopo` followed by the task. For a repository
install, use `<project>/.claude/skills/`. Personal local copies do not travel
into Claude cloud sessions.
[Claude Code skills](https://code.claude.com/docs/en/skills).

### Google Antigravity

```sh
mkdir -p "$HOME/.gemini/config/skills"
cp -R skills/dashboard-contributions-loopo "$HOME/.gemini/config/skills/"
```

Use `/dashboard-contributions-loopo` where slash invocation is available,
or ask the agent to use the skill by name. For a repository install, use
`<project>/.agents/skills/`. In the IDE, inspect active skills in Customizations.
Remote agents need repository skills or an account upload; a local global copy
is not a remote install.
[Antigravity skill discovery](https://antigravity.google/docs/skills/).

### Claude account upload

Download [dashboard-contributions-loopo.zip](https://github.com/Amr-Zain/dashboard-contributions/releases/download/v2.0.0/dashboard-contributions-loopo.zip)
and upload it through Claude's skill customization interface. The archive
contains the complete `dashboard-contributions-loopo/` folder. Enable it and
ask Claude to use it. Local Claude Code installation is separate.
[Claude skill uploads](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### Keep or install the original

The unchanged skill is still at `skills/dashboard-contributions/` in v2.0.0.
Use the same copy commands with that folder name, or pin the original release:

```text
$skill-installer install https://github.com/Amr-Zain/dashboard-contributions/tree/v1.3.0/skills/dashboard-contributions
```

The original upload is [dashboard-contributions.zip at v1.3.0](https://github.com/Amr-Zain/dashboard-contributions/releases/download/v1.3.0/dashboard-contributions.zip).
The v2 release also ships that original skill under `dashboard-contributions.zip`.
Use `dashboard-contributions` for the older base and
`dashboard-contributions-loopo` for the migrated base; their names and metadata
are distinct. No existing installation is renamed or overwritten automatically.

For updates, fetch the clone, check out the desired release tag, and copy only
the skill you want to update. Restart or refresh the client's skill discovery
when required. This repository does not modify your project or local agent
configuration during installation.

## Try it

“Use dashboard-contributions-loopo to add a paginated Orders resource with
status tabs, a shared date-range filter, an amount slider, cards, and an
inspector. Reuse the current app host and map filters through the API adapter.”

For forms: “Use dashboard-contributions-loopo to add independent media/details
columns and a compact repeatable links array to this schema form.”

For review: “Use dashboard-contributions-loopo to trace this list's filter
state and check selection clicks, nested actions, loading geometry, and RTL.”
