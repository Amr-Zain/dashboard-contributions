# Forms and fields

Choose controls from the user's interaction and the persisted value. Match the
project's actual renderer names, value types, and supported variants.

## Control decisions

| Control                        | Use when                                                                        | Check                                                                                                                    |
| ------------------------------ | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Text or identifier             | Short text, codes, account references, values with leading zeros                | Trim and normalize according to the contract. Keep identifiers as strings.                                               |
| Textarea                       | Plain notes or descriptions that wrap                                           | Apply visible limits and retain line breaks on read.                                                                     |
| Email, URL, phone, or password | The input has a known format or needs a specific keyboard or visibility control | Match backend format. For phone, preserve country code and national number. Keep credential creation and reset explicit. |
| OTP or code slots              | A user enters a verification code                                               | Support paste and the expected length. Resend and expiry belong to the verification workflow.                            |
| Numeric                        | Counts, limits, and quantities that participate in arithmetic                   | Set permitted range and precision. Preserve zero and use the API's exact decimal representation for money.               |
| Currency or percentage         | A number's unit changes interpretation                                          | Put the unit in the label or control. Confirm decimal versus minor units and percentage scale.                           |
| Native select or menu          | One option from a short, known set with limited space                           | Show an explicit empty choice if optional. Preserve scalar type and disabled values when appropriate.                    |
| Radio group                    | A few mutually exclusive options need to remain visible                         | Use labels that make differences clear. Give the group a label.                                                          |
| Checkbox or checkbox group     | Explicit acknowledgement or several choices from a short set                    | Validate consent as true where required. Distinguish unchecked, unset, and an empty collection.                          |
| Switch                         | A reversible binary preference                                                  | Make clear whether it saves immediately or with the rest of the form. Revert or explain failed immediate saves.          |
| Combobox or remote lookup      | One choice from a large or searchable set                                       | Store its ID. Resolve the saved label even when it is outside the current options page.                                  |
| Multi-select                   | Several relationships from a larger set                                         | Make selected items removable and visible. Define disabled, fixed, and select-all semantics.                             |
| Permissions picker             | Several capabilities with groups or dependencies                                | Use backend-defined permissions and dependencies. Verify what bulk selection applies to.                                 |
| Date, time, or datetime        | The backend stores a calendar day, time of day, or timestamp                    | Preserve precision and timezone semantics. Use explicit rules for past dates and bounds.                                 |
| Date range or multiple dates   | A reporting interval or independent selected days                               | Confirm inclusive endpoints, partial ranges, and boundary serialization.                                                 |
| Slider or range                | Approximate selection on a bounded scale                                        | Show the current value and units. Provide keyboard operation or direct entry when precision matters.                     |
| Color or map control           | The stored value is a color or coordinate                                       | Support precise entry and validation where users need it. Provide readable alternatives for color meaning.               |
| Rich text                      | Content legitimately requires formatting                                        | Define the stored format, sanitize output, and handle editor-specific empty values.                                      |
| Localized field                | The same concept has independently editable translations                        | Follow locale keys, required languages, direction, and fallback behavior individually.                                   |
| File, image, or media upload   | A record accepts attachments or assets                                          | Validate count, size, and type. Follow the transport's token or file contract.                                           |
| Repeatable group or object     | One save owns ordered nested rows or structured values                          | Preserve persisted row IDs and order. Handle indexed errors, deletion, and stable keys.                                  |
| Hidden or custom               | A submitted derived value or a domain interaction needs special handling        | Keep authorization in the server. Custom fields need labels, accessibility, validation, and a clear value shape.         |

## Choose the surface

Use a short dialog for a focused contextual action. Use a detail-adjacent
drawer or sheet when the user needs reference context. Use a dedicated page for
large edits, deep links, or drafts. Group fields by task with sections or tabs.
Use a wizard where steps have dependencies or a meaningful sequence.

For conditional fields, define whether hidden values should be retained,
cleared, or omitted. For dependent lookups, cancel stale requests, clear invalid
children, and preserve a valid saved selection during hydration. Expose loading,
empty options, and retry states distinctly.

## Trace create and edit separately

Start with the backend shape and trace four seams:

1. Create defaults and edit hydration. Translate API values to control values
   exactly once. Keep saved relationships and attachments visible.
2. Client validation. Put errors near inputs and ensure users can reach errors
   inside sections, tabs, repeaters, or other locales.
3. Update mapping. Preserve distinctions between omission and explicit clears.
   Treat false, zero, and leading zeros as meaningful. Map nested values in the
   adapter and keep labels outside identifier payloads.
4. Submission and recovery. Map backend field errors, lock repeated submissions
   while pending, retain edits on failure, and clear the draft on success according
   to the host's behavior.

For an image edit, a useful contract model is **retain existing / replace /
remove**. Unchanged media can be represented by omission when the API specifies
it. Replacement can use a returned upload token. Removal can use null or a
dedicated command if the API exposes it. Exercise all supported paths and confirm
what happens if upload succeeds and the record save fails.

## Loopo form engine

Use `.form.json` with the CRUD host or `SchemaFormWorkspace`. Presentations
include `simple`, `sections`, `cards`, `bento`, `tabs`, `wizard`, `inline`, and
`settings`. Use `SchemaFormDialog`, `SchemaFormSheet`, `SchemaFormDrawer`, or
`SchemaFormBottomDrawer` for contextual edits rather than rebuilding submission
and overlay lifecycles. Check the exported props and registry in the checkout.

For independent side columns, set `presentation.sectionLayout: "split"` and
`columnRatio` (`4:8`, `5:7`, `6:6`, `7:5`, or `8:4`); groups choose
`column: "start"`, `"end"`, or `"full"`. Same-column groups stack independently;
a full-width group ends the current split band. Use row-aligned layout only
when matching rows is intended. `sectionNav` accepts `auto`, `sticky`, `none`,
or an object with `mode`, `minSections`, and `stickyTop`. Overlays suppress
page section navigation. Bento supports `framed: false` and plain surfaces.

Group surfaces stay neutral (`bg-fu-sunken` / `bg-fu-surface`); tone metadata
does not require a tinted group background. Standard controls use the existing
shared height (`h-11`); multiline editors and upload previews retain natural
height. Reuse form widgets (readiness, summary, callout, danger zone, etc.)
through their actual contracts rather than inserting JSX into JSON.

### Date controls

Use the form date renderers and shared `DateRangePopover` for matching field
and filter behavior. `date-range` configuration lives in `date`, including
`minDate`, `maxDate`, `allowPast`, `allowFuture`, `numberOfMonths`,
`rangeStartKey`, `rangeEndKey`, `showCompare`, and `compareKey` where relevant.
Do not confuse date-only local calendar values with UTC timestamps. Trace the
renderer before choosing immediate versus Apply commit behavior; the shared
popover supports both. Verify preset → manual range, same-day range, reversed
bounds, cancel/reopen, clear, and Arabic calendar direction.

### Repeaters and objects

An `array` field uses `array.itemFields`, not a separate child form. Available
array options are `variant: "cards" | "compact"`, `addLabel`, `itemLabel`,
`itemTitleField`, `itemSubtitleField`, `emptyTitle`, `emptyDescription`,
`reorderable`, `duplicable`, `collapsible`, `defaultCollapsed`, `confirmRemove`,
`minItems`, and `maxItems`. Choose cards for rich nested editing and compact
rows for short repeated values. Ensure min/max are consistent with defaults
and validation; UI limits alone do not establish API validation.

The engine supplies live summaries, collapse/expand, error reveal, duplicate,
remove/undo, and reorder controls. Keep persisted item IDs distinct from
internal UI keys; duplication must follow the domain's persisted-ID contract.
Test index-specific errors after move/remove, min/max boundaries, undo,
collapsed invalid rows, and submitted order. Reorder must remain usable with
Move Up/Down controls; drag is an enhancement and motion respects reduced
motion. These operations edit the draft, not an independently saved child API.

An `object` field uses `object.fields`, optional `columns`, `surface`, and
`collapsible`. See the two apps' Loopo form schemas, especially the all-fields,
Product Editor, Shipping Method, Article Editor, and payout settings examples.

### Engine behavior to rely on

These rules describe `@repo/forms` after its refactor (see
`docs/dashboard/forms-refactor.md` and `packages/forms/README.md` where present).
Check that they still hold before you depend on them:

- **One check before a save.** It covers the schema and the custom rules of
  every visible field at any depth, including tabs and steps that are not open
  and repeater rows. Hidden fields are skipped. Save is never disabled because
  the form is invalid: each press checks everything again and shows the reason.
- **Actions.** `visibleWhen`, `disabledWhen` and `confirmation` apply to submit
  actions too, and they are checked again when the action runs. An action with a
  `permission` stays hidden until `registry.authorize` allows it, and the server
  must check the permission as well. Enter presses the first visible submit
  action; in a wizard it opens the next step.
- **Uploads.** Submit, reset, Next and "Discard draft" wait for running uploads.
  An upload result is applied to the value the form holds when it arrives.
- **Dates.** A pair uses an `afterField` or `beforeField` rule. The picker and
  the validator share the same pairing, and both work inside a row.
- **Hidden values.** `clearWhenHidden` and the effects run until the values
  settle, also inside rows and objects. Hosts and drafts are notified once.
- **Drafts.** `FormDraftBoundary` is the only draft lifecycle. A definition opts
  in with `draft: { key }`. A host that passes `onDraftReset` owns the draft
  itself. `useDraftSaveGate` keeps the draft until the host confirms the save.
  Drafts drop sensitive values and local files. Mount one `FormDraftProvider`
  and one `FormDraftBar` for the app area.
- **Overlays.** `SchemaFormDialog`, `Sheet`, `Drawer` and `BottomDrawer` accept
  every `SchemaForm` prop and guard unsaved changes. Do not rebuild headers,
  scrolling or dirty-state guards in an app action.
- **Paths.** Inside the package, paths use brackets (`items[0].title`). Convert a
  dotted server error key at the boundary, so that `tags.0` or `title.ar`
  appears on its input.

### Demo form patterns (BRD demo)

The demo's create and edit pages (`demo-form-page.tsx`,
`demo-form-definitions.ts`, `demo-form-fields.ts`, `demo-form-codec.ts`) show how
to build a schema form for each module in TS and still validate it as a contract:

- **Builders, then parse.** `schemas/demo.form.json` is only a stub. A small kit
  (`kit()`, which returns `chips`, `picker`, `cards`, `money`, `percent`,
  `slider`, `localized`, `photos`, `files`, `note`, `widget` and others) builds
  the sections for each module, mode, record and locale. The result goes through
  `formDefinitionSchema.parse`. The definition `id` includes the record status.
- **Layout.** It uses `presentation.type: "cards"`, `sectionLayout: "split"`,
  `columnRatio: "8:4"` and `actionsPlacement: "sticky"`. The main fields go in
  `column: "start"` and context in `column: "end"`. Live side panels (account
  contact, package terms, a balance `PillMeter`, a money split recomputed from
  the current sliders) are `custom` widgets registered in `registry.widgets`.
  Static guidance is a `callout` widget, which may have `visibleWhen`.
- **Choosing a control** (tests lock these in):
  - Fixed short sets and statuses use `radio` with `variant: "badge"` and a
    `tone` and `icon` for each option. A status is never a select.
  - Choices that need a description use `radio` with `variant: "cards"`.
  - Linked records and lists an administrator can extend (cities, categories,
    roles, document types) use `combobox` or `multi-select`. Keep a stored value
    as an option even when it is no longer active.
  - Every rate is `percentage` with `variant: "slider"` and min and max rules.
    Bounded durations are `slider` with a `slider.unit`. Money is `currency`
    with an explicit code and precision. Counts are `number` with `step: 1`.
  - Bilingual text is `multi-language` with each language's `direction` and the
    UI locale as `defaultLanguage`. `registry.translateText` provides an
    explicit Translate action; translation never runs on blur.
  - Dependent lists use `options: { type: "dependent" }` with
    `clearFieldsOnChange` and `clearWhenHidden`.
- **Status and reasons.** Offer only the states allowed on create. If only one
  state is possible, submit it without asking. A required reason textarea
  appears when the chosen status is Rejected or Suspended.
- **Codec.** `readDemoRecordFields` and `writeDemoRecordFields` convert between
  a record and form values in one place. An emptied control overwrites the
  stored value (`value ?? ""`), and zero stays zero. A test saves every
  unchanged seed record and expects no change. Create leaves identity, price
  and parties empty on purpose. New records take their rates and deadlines from
  platform settings; existing records keep their own.
- **Locked fields.** Fields that a workflow state freezes (an auction's terms
  after it starts) get `disabled` in the form, and the store rejects the change
  as well.
- **Cross-record rules.** Rules that need other records (a unique phone, a
  duplicate city in a repeater, an amount within the balance) are named
  `custom` resolvers in `registry.validators`, optionally limited with `when`.
  Shared money rules live in a pure module (`demo-brd.ts`) that forms, record
  pages and seed data all use.
- **Drafts.** The draft key is `<area>:<module>:<record id|new>`. A draft
  belongs to the status it was written in, so a workflow action invalidates it.
  The page rethrows a failed save so that the draft stays. A test checks the
  restored badge and that "Discard draft" goes back to the saved value.
