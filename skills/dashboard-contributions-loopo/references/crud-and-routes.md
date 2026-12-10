# CRUD and routes

Use this guide to add a resource, edit an existing operation, or decide when a
workflow needs its own page. Substitute the project's routes, permissions, and
API conventions for the illustrative examples.

## Find the owner

Follow the address or action in the UI to its route registration. For generated
pages, follow the resource ID through any metadata catalog, lazy loader, host
wrapper, and per-operation override. Then find the resource query/mutation
adapter, permission policy, navigation links, translations, and adjacent tests.
Look at the resolved output of factories that add default fields, columns,
actions, or routes.

Keep response normalization and payload mapping with the adapter. Keep domain
decisions close to the capability. Keep route loading, shell integration, and
query providers with the host that already owns them.

## Add a resource

1. Confirm the permitted operations and endpoint contracts. For each operation,
   identify the role, ID shape, request, expected response, and failure behavior.
   A list response may contain summary records with fewer attributes than detail.
2. Define the resource adapter. Normalize records and metadata, forward existing
   cancellation signals, and map list filters/sort keys to allowed API parameters.
   Parse the fields the UI actually uses and preserve IDs across row, route, and
   mutation boundaries.
3. Add the minimum surfaces. A read-only audit resource might need list and
   detail. An editable singleton might need one settings page. A workflow
   transition might be a contextual action with its own permission and review step.
4. Wire actions into the normal entry points. Match surface metadata and loaded
   implementation where both exist. Verify direct access as well as navigation
   visibility, and link only to registered surfaces.
5. Revalidate affected queries. After saving, update or invalidate the detail,
   dependent lists, and summaries that use the changed data. Check that refresh,
   navigation, and draft reset follow the established behavior.
6. Add localized labels and meaningful pending, empty, denied, and retry states.
   Check accessibility and responsiveness at the operation's real entry points.

| Operation         | Verify                                                                                                     |
| ----------------- | ---------------------------------------------------------------------------------------------------------- |
| List              | Search, fixed scope, sort, filter, paging, visible columns, links, and permission.                         |
| Show              | Parse the route ID, query the right record, and distinguish missing, forbidden, and failed responses.      |
| Create            | Use create defaults, submit once, and navigate to the intended list or new record.                         |
| Edit              | Hydrate saved values independently of create, map changes for update, and show the persisted result.       |
| Delete or archive | Apply the actual operation and permission, name consequences, and invalidate affected lists and summaries. |

## Edit an existing operation

| Requested change            | Code to inspect                                                  | Regression to check                                                                                          |
| --------------------------- | ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| Add a form field            | Form and edit defaults, validator, adapter, and error mapping    | Older records and drafts can still open. Blank, zero, false, null, and omitted values retain their meanings. |
| Add a column or filter      | Row normalization, column/filter factory, query state, list API  | Sorting and filtering operate on the expected scope. URL state survives reload.                              |
| Add a detail section        | Active show component, related query, links, permissions         | An optional or denied section leaves the main page useful. Check the inspector independently.                |
| Add or restrict an action   | Route or action permission, adapter, role policy, adjacent flows | Direct navigation or request respects the same permission. Success, retry, and invalidation still work.      |
| Rename or relocate a screen | Metadata, route, navigation, breadcrumbs, translations           | Existing links still resolve or follow the intended migration.                                               |

## Worked example

An order admin needs to edit a delivery date. Follow the order's edit action to
the loaded form. Check whether the backend stores a date-only string, a local
appointment, or an absolute timestamp. Hydrate saved dates from existing
records and use the matching control. Map the field through the update adapter
and leave the create payload as defined by the API. Add the value to the detail
view if the task needs it there. Verify editing an old record, saving a new date,
clearing where allowed, reopening detail, and accessing the edit route as a
restricted actor.

For a multi-record reassignment instead, use a contextual action that explicitly
owns eligibility, confirmation, and partial failure behavior. A bulk mutation
needs a contract for either selected IDs or the whole filtered result.

Use the [actions and workflows guide](actions-and-workflows.md) for placement,
confirmation, execution, and recovery.

Use the [verification guide](verification.md) to check each affected operation
with curl before building and through the normal UI after implementation.

## App Starter Loopo integration

Use Projects in the target app as the end-to-end example. Keep its API adapter,
`schemas/projects.{table,form,view}.json`, and named bulk handlers within the
capability. Register the resource ID and supported surfaces in metadata and the
lazy catalog, then use the app's `defineSchemaCrudModule`. Check each host's
options instead of copying the dashboard host into provider.

Projects illustrates numeric IDs and a paginated `{ data, meta }` response, not
a universal backend contract. Its list adapter maps UI paging and filters to
API `page`, `per_page`, `search`, `status`, `sort`, and `order`. Optional demo
filters include `updated_on`, `updated_days`, `updated_from`, `updated_to`,
`detailed_only`, and `recent_only`. A new resource must explicitly map and
implement its own parameters; adding a toolbar definition creates no endpoint.

Use schema workspaces for complete local fixtures and standalone workflows;
do not silently replace a server-paged host with client filtering. Keep local
demo state separate from persisted production resources.
