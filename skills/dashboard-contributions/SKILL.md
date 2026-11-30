---
name: dashboard-contributions
description: Create, edit, and review dashboard CRUDs, forms, tables, detail views, and workflow pages in an existing codebase. Use when extending a resource, choosing field or column patterns, or writing dashboard contribution guidance.
---

# Dashboard contributions

Use the current project's conventions and working examples. Establish the user
task, the data and operations it needs, and which roles can access each surface.
A schema, component export, or planned feature only establishes its own
capability. Trace the running app's wiring to establish what users can access.

## Find the entry point

- For an edit, start at the visible route or action. Follow its route or registry
  into the resolved page, then through its form, column or detail definition
  and the query or mutation adapter. Check wrapper defaults, factory output,
  overrides and permissions before editing a shared definition.
- For an addition, find the closest working example in the same app. Check the
  API's identifiers, supported operations, list filters, ordering, pagination,
  payloads, and errors. Wire only the surfaces and actions required by the task.
- Prefer an existing resource host for a standard list or single-record save.
  Use a named renderer, action or content slot for a local extension. Use a
  custom page for independent queries, saves, or a workflow that needs control
  over state and layout. Keep other surfaces on their existing entry points.

## Choose forms, tables and details by task

| Task                         | Selection criteria                                                                                                                                                                                                                                                                                   |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Edit fields                  | Use visible choices for a small set, a select for compact browsing, and a searchable picker for large relationships. Store the API identifier and display a readable label. Use text for formatted identifiers, numeric input for arithmetic, and date or datetime according to the API's precision. |
| Organize a form              | Use a page for long edits, drafts or a shareable route. Use a dialog for a short focused action. Group related fields into sections or tabs and use a wizard when steps have a meaningful order.                                                                                                     |
| Create or edit a record      | Trace defaults, saved-value hydration, validation, payload mapping and success navigation separately for create and edit. Check omission versus clearing, retained uploads, field errors, failed retries and duplicate-submit prevention.                                                            |
| Choose list columns          | Lead with a stable record identity. Pick fields that users compare, use readable labels for statuses, and make frequently reused identifiers copyable when permitted. Use exact units, currency and time precision. Give links and actions clear labels.                                             |
| Choose a list presentation   | Use a table for cross-record comparison and cards or a compact list for identity-first browsing. Preserve search, filtering and selected state where the app supports it. Check whether sorting, totals, export and bulk actions apply to loaded rows or the full result.                            |
| Create or edit a detail view | Use an inspector for quick context and a dedicated route for deep links, related records or substantial actions. Lead with identity, status and key facts. Group related information and leave workflow decisions in the capability that owns them.                                                  |

When documenting available options, distinguish those actually used by each app
from shared types, direct component APIs, and features that require host or
backend support. Include rarely used controls and columns with their tradeoffs.
Cite a real consumer when one exists. For an option with no observed consumer,
name the scope searched and point to the contract or renderer.

## Complete the change

For new CRUDs, trace authorization, route or registry registration, API mapping,
labels/navigation and query invalidation through each operation. For edits, check
existing data, deep links, other callers and the normal save or cancel destination.
Hidden controls alone cannot enforce access.

Select checks that exercise the affected entry point. Cover the relevant
permission states, pending and failure recovery, reload/back behavior, narrow
screens, supported locales and keyboard interaction. Keep source inspection and
automated evidence distinct from behavior verified in a live session.
