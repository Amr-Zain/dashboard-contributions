---
name: dashboard-contributions
description: Create, edit, and review dashboard CRUDs, forms, tables, detail views, and workflow pages in an existing codebase. Use when extending a resource, choosing field or column patterns, or writing dashboard contribution guidance.
---

# Dashboard contributions

## Agent workflow

### 1. Trace the entry point

Identify the target app, resource, operation, and actor. Read the project's
instructions and find the closest working screen. For an edit, start with the
visible route or action and follow it to the resolved component or generated
resource. Trace the definition, renderer, query or command, API adapter, and
adjacent tests. Check calculated defaults, registry overrides, and conditional
surfaces that a source search for the visible label could miss.

Record the identifier type, field and list request shapes, permission gates, and
expected destination after success. For multiple dashboard apps, check each
app's host and actual consumers before assuming they share features.

### 2. Verify the API and baseline UI

Before implementing API-backed UI, run the affected requests with curl using
the intended actor and safe fixtures. Reproduce the existing UI flow in a
browser when it exists. Confirm the contract before building on it. Follow
[dashboard verification](references/verification.md) for requests, fixtures,
and how to report unavailable checks.

### 3. Choose the smallest working composition

Use the existing resource host for standard list and single-record saves. Use
a named renderer, action, or content slot for a local extension. Move to a
custom page when the task needs independent queries or saves, ordered mutations,
or a dedicated workflow. Preserve the existing route and surrounding lifecycle
when a hosted custom section or page can express the change.

Open the reference that matches the task:

| Task                                                                       | Reference                                                          |
| -------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| Add a CRUD, modify an operation, or register a page                        | [CRUD and routes](references/crud-and-routes.md)                   |
| Choose fields, form layout, validation, options, or upload behavior        | [Forms and fields](references/forms-and-fields.md)                 |
| Choose columns, list layouts, filters, inspectors, or detail sections      | [Tables and detail views](references/tables-and-detail-views.md)   |
| Wire commands, contextual forms, bulk actions, or state transitions        | [Actions and workflows](references/actions-and-workflows.md)       |
| Build an overview or follow a complete dashboard feature                   | [Dashboard overviews](references/dashboard-overviews.md)           |
| Audit current support, evaluate UX and code, or write a contribution guide | [Review and documentation](references/review-and-documentation.md) |

### 4. Carry the change through the normal user flow

For implementation, follow the data from the persisted record into the UI and
back through the adapter. Check create and edit separately. Keep public IDs,
permission boundaries, established payloads, and query keys stable unless the
task changes them. Apply revalidation or invalidation to every affected view.
For a review or documentation task, follow the same path in source and explain
the actual behavior with evidence.

### 5. Verify and report

Run the project's relevant automated checks. Exercise each affected CRUD and
action through its real browser entry point, then confirm writes by rereading
the API. Check loading, error recovery, permissions, narrow screens, keyboard
operation, supported LTR and RTL locales, and icon behavior. Record observed
curl and UI outcomes separately and identify any unverified case.
