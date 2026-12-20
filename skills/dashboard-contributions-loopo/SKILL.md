---
name: dashboard-contributions-loopo
description: Create, edit, and review dashboard resources on the App Starter Loopo schema engine base. Use for its CRUD hosts, list filters and inspectors, forms, repeaters and drafts, detail and record overview pages, workflow pages such as review queues and boards, analytics, and shared UI extensions; use dashboard-contributions for the older generic base.
---

# Dashboard contributions — Loopo base (v2)

Use this skill for the App Starter Loopo migration and compatible descendants.
Keep the existing resource lifecycle and compose the shared engines. Do not
migrate an unrelated dashboard to Loopo merely because this skill is installed.
The original `dashboard-contributions` skill remains available for older bases.

## Trace before changing

Read the repository and nearest app instructions, `docs/architecture.md`, and
`docs/dashboard/{README,patterns,verification}.md`. Start from the actual route
or trigger and trace metadata → catalog → app host → capability schemas and
registries → engine → adapter → tests. Inspect resolved defaults and overrides.
Check dashboard and provider consumers separately; they own distinct auth,
permissions, navigation, and host policy. Keep storefront conventions separate.

For API-backed changes establish ID types, list/request shapes, create defaults,
edit hydration, permissions, and success destination. Verify affected requests
with an authorized actor and disposable data when available; report unavailable
checks without inventing results. Reuse the closest working screen: Projects
is the standard API-backed list, and Loopo workspaces demonstrate local schemas.
Where the base ships the BRD administration demo
(`apps/dashboard/src/features/demo/`), it is the reference for local lists with
linked scopes, forms built in TS with drafts, record overviews, workflow pages
and analytics. Copy its patterns, not its business rules.

## Choose the owning layer

- Ordinary API CRUD: the app's `defineSchemaCrudModule` and existing resource
  host, with capability-owned API parsing, payload mapping, and policy.
- Local collection, standalone form, or analytics: `SchemaListWorkspace`,
  `SchemaFormWorkspace`, or `SchemaShowWorkspace` from `@repo/dashboard-runtime`.
- One exception: a named field/cell renderer, action handler, or content slot.
  A workflow with independent queries or saves may need a custom page: a
  decision queue, a stage board, a money explanation or a settings comparison.
- Business rules, eligibility and figures: a pure module without UI, with its
  own tests. Every surface that shows a figure or offers an action calls the
  same function, and the store or server enforces the rule again. Route modules
  never hold workflow policy.
- Reusable primitive: `@repo/ui`. Reusable Loopo presentation: `@repo/dashboard-ui`.
  Engine behavior belongs to its owning forms, table, actions, or resource-view
  package; integration belongs to dashboard-runtime. Shared packages never
  import apps, and dashboard-ui stays independent of form/table engines.

Keep `.table.json`, `.form.json`, and `.view.json` under the capability's
`schemas/` directory. Definitions stay JSON safe; components, clients,
callbacks, parsers, and executable policies belong in typed registries/adapters.
Check the current contracts, renderer, host restrictions, and real consumers
before adding schema options. Extend all those seams when support is missing.

## Choose a task reference

| Task                                                               | Read                                                               |
| ------------------------------------------------------------------ | ------------------------------------------------------------------ |
| Package ownership, source paths, Loopo tokens, React composition   | [Architecture and UI](references/loopo-base.md)                    |
| Resource, route, API adapter, metadata/catalog                     | [CRUD and routes](references/crud-and-routes.md)                   |
| Fields, layouts, dates, repeaters, overlays, codecs, drafts        | [Forms and fields](references/forms-and-fields.md)                 |
| Lists, filters, linked scopes, inspectors, related sheets, details | [Tables and detail views](references/tables-and-detail-views.md)   |
| Review inbox, stage board, finance, settings readiness pages       | [Workflow pages](references/workflow-pages.md)                     |
| Commands, confirmations, bulk operations, contextual forms         | [Actions and workflows](references/actions-and-workflows.md)       |
| KPI, chart, cohort, and analytics composition                      | [Dashboard overviews](references/dashboard-overviews.md)           |
| Source audit, supported versus demonstrated features, guides       | [Review and documentation](references/review-and-documentation.md) |
| Checks and observable API/browser outcomes                         | [Verification](references/verification.md)                         |

## Carry through and verify

Trace persisted values into controls and back through the adapter. Verify create
and edit separately, preserve meaningful zero/false/null/omitted values, and
refresh affected lists, inspectors, details, and summaries after mutations.
Keep demo auth, credentials, and temporary records separate from real APIs.

Use existing Loopo components and compound composition before adding markup.
Follow the project's `--fu-*` tokens and meaningful `LoopoIcon` names. Add EN/AR
labels and check keyboard, narrow layouts, RTL, pending/error/retry behavior,
selection, and nested interactive targets. Use Western digits and the app's
formatters in both languages, keep closing overlays mounted, and update the
page's skeleton when its layout changes. Run `audit_ui` for changed UI when
available as required by this base; if unavailable, record that limitation and
perform the local checks rather than claim the audit passed. Run relevant
package checks and the owning guide's gates; update owning docs when setup or
interfaces change. Report source evidence, automated checks, API observations,
and browser observations separately. No runtime check is implied by this skill.
