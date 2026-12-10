# Dashboard overviews

An overview should help a person see what needs attention and reach the
relevant working screen. Build it around that decision and the actor's scope.

## Add or edit an overview

1. Trace the overview route, loader, permission, and query adapters. Find
   existing metric, chart, and loading components before adding a new display.
2. Define each metric by scope, unit, time range, aggregation, and source.
   Use the correct account or role filter. Render zero as a result and give
   unavailable data its own state. Keep aggregate queries separate from a
   paged list when their scope differs.
3. Choose the display that answers the question. Use a number or summary card
   for a current total, a line chart for change over time, bars for category
   comparisons, or a compact list for work that needs an immediate action.
   Include readable labels and a data alternative for meaningful charts.
4. Link actionable summaries to the corresponding list and restore the
   intended filters. Keep role-dependent queries and links guarded.
5. Match loading conditions at the page and query levels. Handle independent
   failure or retry for sections that can settle separately. Check narrow
   widths and localized number, currency, date, and direction formatting.

## Follow one feature end to end

A team needs to track incoming vendor reviews, edit review metadata, and approve
eligible records. The resource is server-paged and approval has a distinct
permission.

| Surface         | Design and implementation                                                                                                                                                                                                      |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Overview        | Show the count of pending reviews for the current actor. Link to the list with its status filter applied.                                                                                                                      |
| List            | Use the vendor name as the record link. Show submitted time, status, and owner. Map filters and sorting to the paged API.                                                                                                      |
| Create and edit | Use a searchable vendor picker for a large directory and store the vendor ID. Hydrate saved labels on edit and compare create and update payloads.                                                                             |
| Detail          | Make the review shareable by route. Render record facts first and fetch related history under the applicable access rules.                                                                                                     |
| Approve         | Show a named command only for actors with access. Recheck eligibility at execution and handle a stale record. After success, update detail, list, and overview count.                                                          |
| Verify          | Open the list from its overview link, create and reopen a record, edit existing data, approve an eligible record, and reload the affected screens. Exercise denied and failed operations and check that retry stays available. |

Use the [CRUD](crud-and-routes.md), [forms](forms-and-fields.md),
[tables and detail](tables-and-detail-views.md), and
[actions](actions-and-workflows.md) guides for the work at each step.

Use the [verification guide](verification.md) to check the API, browser flow,
RTL layout, and icons for each affected surface.

## Loopo analytics

Use `SchemaShowWorkspace` and `.view.json` for schema analytics. The Loopo
`/analytics`, `/audience`, `/performance`, and `/revenue` schemas demonstrate
Bento metrics/charts; confirm each app's actual route and data. Build from the
existing KPI cards and pure-SVG chart components in `@repo/dashboard-ui/loopo`.
Available components include `CapsuleBars`, `StackedBlocks`, `LineHighlight`,
`LoopoDonut`, `PillMeter`, `HatchTrackList`, and `CohortMatrix`; check exports
and renderer mappings for other families. Keep `DashboardChart` token-bridged
where already used. Do not introduce a competing chart theme or dependency
for an existing Loopo visualization.

For a store overview, define revenue, orders, conversion, and average order
value separately. Daily revenue versus the previous period needs aligned dates
and units; campaign markers need their own event data. Channel revenue needs
a declared attribution scope. Monthly cohorts need a cohort definition and
denominator and must distinguish not-yet-observed periods from zero retention.
Use the appropriate registered chart/node; JSON cannot embed component props
with callbacks. Bind interactions and analytics toolbar adapters explicitly
through the app registry. A chart node creates no aggregation API.
