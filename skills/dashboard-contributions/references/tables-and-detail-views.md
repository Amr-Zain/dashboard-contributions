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
