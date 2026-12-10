# Tables and detail views

Use a table for comparison and repetitive work, a card or short list for scanning
identity and status, and a detail page for context and decisions. Locate the
actual column and detail renderers and their data sources before choosing a pattern.

## Column choices

| Column or cell                  | Use when                                                        | Check                                                                                                     |
| ------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| Entity                          | Label, avatar, or subtitle identifies a record                  | Use a stable ID for links and selection. Give the main identity a predictable link.                       |
| Text or multiline               | The user needs a label, short note, or description              | Make wrapping deliberate. Put long content in detail or an accessible disclosure.                         |
| Copyable text                   | A reference, email, or identifier is reused elsewhere           | Copy exactly the permitted display value and provide feedback.                                            |
| Number, currency, or percentage | Users compare quantities                                        | Sort underlying values, align numbers, and keep units, precision, and missing values clear.               |
| Date, time, or datetime         | Users compare schedule, chronology, or freshness                | Format for the locale and sort the actual date or timestamp. Set the timezone according to the domain.    |
| Status, boolean, or badge       | A state or category helps users prioritize                      | Provide a label in addition to color. Use a toggle only if the row supports that mutation and permission. |
| Thumbnail or avatar             | The image distinguishes the entity or asset                     | Reserve space, give it appropriate alt text, and handle unavailable images.                               |
| Tags or list                    | Several compact labels convey useful context                    | Bound visual density and provide a way to see omitted items.                                              |
| Progress or rating              | The data has a meaningful numeric scale                         | Show an accessible value and meaningful bounds.                                                           |
| Related link                    | Users need to follow a relationship                             | Only navigate when a destination ID and permission are available.                                         |
| Row actions or selection        | A row or selected set supports operations                       | Keep contextual labels, keyboard access, and explicit selection scope.                                    |
| Expand or drag handle           | Short nested content or manual ordering is integral to the list | Check renderer support. Provide keyboard access and a real persistence contract for reordering.           |

## Query and interaction boundaries

- Use client sorting and filtering for a complete local collection. For server
  pagination, use supported API parameters for any operation that promises
  full-result ordering or filtering. Label loaded-page totals accordingly.
- Trace each filter value from the control through URL or view state to the API.
  Reset paging when filters change, preserve fixed scopes, and distinguish a
  filter draft from an applied value. Deep links should restore the same state.
- Use simple filters inline and group less common controls in a filter panel.
  Give the user clear active filters, reset behavior, and a way back from an
  empty result.
- For bulk work, define whether selection means visible records, explicit IDs,
  or all matches. Handle ineligible rows and partial failures. Use the same
  scope discipline for export and aggregates.
- Keep table overflow contained and essential links and actions reachable at
  narrow widths. Use virtualization where scale calls for it and the
  composition supports a bounded viewport. Preserve loading geometry and show
  distinct empty, failure, and retry states.

## Choose a detail surface

| Surface                             | Best fit                                             | Data responsibilities                                                                              |
| ----------------------------------- | ---------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| Inspector, drawer, or quick preview | Read a few facts while browsing                      | Know whether it receives a list summary or loads full detail. Guard extra queries and actions.     |
| Dedicated detail route              | Shareable record, full context, related sections     | Parse the route ID, guard access, fetch detail, and support reload and back navigation.            |
| Hosted detail override              | Custom layout with the standard record lifecycle     | Reuse the host's loaded record and action plumbing. Pair the custom layout with its loading state. |
| Workflow page                       | Independent queries, decisions, or ordered mutations | Own permissions, related queries, recovery, and pending states for each operation.                 |

Lead with identity, textual status, and the next relevant action. Use key/value
rows or fact tiles for decision context, sections or tabs for related work, and
compact collections for secondary records. Link to a filtered list for a large
relationship. Use a stepper for stages, a timeline for recorded events, and
a progress indicator for measurable completion. Show uploaded media and recorded
changes using the same access and formatting rules as the feature.

## Worked example

A support queue lists case number, subject, owner, status, and last update.
Make the case identity the detail link. A status filter belongs in the server
query if the queue is paged. A quick inspector can show those summary facts
and a link to the case. Keep internal notes and transfer actions in the detail
query and guard them by role. Check a changed status in the list, inspector,
and detail after the mutation.

## Standard Loopo list composition

Start with Projects in the target app for API-backed lists. For a complete
local collection use `SchemaListWorkspace` with `.table.json`, typed fixtures,
and named handlers. Keep the toolbar, tabs, active badges, table/cards, bulk
bar, and inspector in one engine composition instead of separate page replicas.

Use `toolbar.variant: "filters-tabs"` when status tabs are useful.
`toolbar.segmentedTabs` binds `field`, `items` (`value`, `label`, optional
`icon`/`count`), `showAll`, `allLabel`, `allIcon`, `showCounts`, `style`, and
optional `placement`. Do not duplicate that field as a faceted filter or a
separate summary block. Keep the selected tab visibly active in both themes.
Do not derive whole-result tab totals from one server page; verify how the
host supplies/caches counts while prior rows remain visible during refetch.

### Filter authoring

| Need                       | Toolbar contract                                                                                                   | Value and integration                                                                       |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------- |
| One or several choices     | `facetedFilters` with `name`, `title`, `options`, optional `param`, `multiple`, `searchable`, `style`              | Use `multiple: false` for one choice; preserve the adapter's scalar/array convention        |
| One calendar day           | `dateFilters: [{ name, label, field }]`                                                                            | Calendar UI; date-only string; map `field` to the source timestamp                          |
| Reporting dates            | `dateRangeFilter: { name, label, dateField, allowCustomRange, presets }`                                           | Presets have `label` and `days`; trace relative-day versus custom `from`/`to` query mapping |
| Number/currency/percentage | `rangeFilters` with `name`, `title`, `type`, `field`, optional `min`, `max`, `step`, `unit`, `currency`, `presets` | Draft `{ min, max }`; shared dual-thumb slider plus exact inputs and Apply                  |
| Explicit date bounds       | `rangeFilters` with `type: "date"`                                                                                 | Draft `{ from, to }`; shared date-range picker and Apply                                    |
| Less common binary choices | `quickToggles: [{ name, label, description, defaultValue }]`                                                       | Switch rows in the Options popover; map to backend boolean filters                          |
| Engine form filters        | `filters` using form field definitions                                                                             | Check `filter` parameter/operator/backend mapping and host support                          |

Place filter triggers beside search and let the engine wrap responsively.
Dates use the shared field/calendar surfaces; do not add native date inputs
as a second UI. Numeric ranges use sliders with keyboard and exact entry.
Use explicit numeric bounds for server-backed global ranges: inferred bounds
from loaded rows do not establish the full dataset domain.

Date and numeric range drafts commit through Apply; Cancel/dismiss must not
change the query. Reopening starts from applied values. Verify presets, clear,
invalid ranges, open-ended bounds, and reset. Faceted/toggle behavior should
follow its existing component rather than gain an unrelated staged workflow.
Show removable applied badges and reset through `showActiveFilters`,
`showReset`, and optional `activeFiltersPlacement: "below" | "tabs-end"`.
Translate labels and formatted dates; preserve fixed scopes and reset paging.

Sorting is opt-in: `sortable: true` on a data column as well as enabled table
sorting. Utility columns (selection, sequence, actions) do not gain sort
toggles. Do not enable UI sorting for an unsupported backend sort key.
Use stable row IDs for selection and reorder/sort animation. Test rapid sort
changes and reduced motion; do not remount rows to force transitions.

### Cards, actions, and inspectors

Use `explorer.modes: ["table", "grid"]` and `gridVariant: "nested"` for the
standard table/cards switch. Configure `explorer.inspector` with the registered
resource/view. A record uses one `LoopoNestedCard`, with selection and actions
in its header; avoid double padding, duplicate inspect icons, or a Details
button wrapping interactive content. Preserve inline card actions and compact
centered table action cells/header. Utility columns should not consume normal
content-column widths.

Row/card click opens the inspector; when selection is active it toggles
selection. Nested links, buttons, checkboxes, menus, switches, and drag handles
perform their own action without opening the inspector. Verify keyboard entry
and repeat-click behavior, drawer top/side spacing, and focus restoration.
Keep checkboxes centered and checked/unchecked borders consistent. Preserve
rows, counts, toolbar geometry, and bulk bar state through refetch; initial
loading and background fetching are different states.

The current dashboard host builds a table-based inspector through
`createTableInspectorView` and accepts `inspectorExtraColumns`. Provider calls
`prepareSchemaCrud(config)` without that builder and does not expose the same
option. Inspect both hosts before assuming an `explorer.inspector` reference
will produce identical fields; do not replace the full detail view merely to
change a compact preview.

### Resource detail views

Use `.view.json` with the host or `SchemaShowWorkspace`. Lead with identity,
status, and authorized actions; place facts in a main panel and secondary
status/activity alongside. Reuse `stack`, `grid`, `split`, `group`, `tabs`, and
collection nodes from the current resource-view contract. Tabs can carry icons,
counts, conditions, and contained/line styling; visited panels remain mounted
and switch without exit/enter animations. A hidden tab is not a query gate.

Distinguish `record`, `embedded`, `related`, `collection`, `endpoint`, and
`context` controllers. Extra data needs an explicit source, parser, permissions,
and query lifecycle. Named view actions use the shared actions surfaces.
`ResourceView` takes a definition; `ReferencedResourceView` resolves a reference.
`ResourceItem` can reuse item anatomy, but named actions still need executable
registry wiring. Use public exports.

Text fields with simple arrays can render tags; use `format.type: "json"` only
when raw serialization is useful. Prefer semantic fields, timeline, history,
media, attachment, and audit nodes to raw JSON. Copyable identifiers copy the
displayed permitted value, including masking. An attachment reference is not
an automatic download or backend lookup.
