# Actions and workflows

Use this guide to add or edit an action on a resource list, row, inspector,
detail page, or selected set. Follow the [CRUD and routes guide](crud-and-routes.md)
when the operation needs its own route. Follow [forms and fields](forms-and-fields.md)
when the action collects input.

## Choose the action

| Kind                | Use when                                                                     | Verify                                                                                                                                            |
| ------------------- | ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| Link                | Open a route, related record, or filtered list                               | Use an actual link, preserve the intended context, and check destination access on direct navigation.                                             |
| View or disclosure  | Read secondary information without leaving the page                          | Choose an inline disclosure or inspector for short context and a dedicated route for shareable or substantial content. Gate any extra data query. |
| Command             | Perform one operation with known inputs, such as an archive or a safe toggle | Check eligibility and concurrency, show pending feedback, and confirm when users need to review consequences.                                     |
| Form action         | Collect a reason, assignee, schedule, or other value before executing        | Open an accessible form surface and submit through the normal mutation path. Recheck changing conditions on submit.                               |
| Bulk action         | Apply a supported operation to eligible records together                     | Make clear whether scope is selected IDs or all matches. Report success and failure per record when partial completion is possible.               |
| Multi-step workflow | Complete a sequence with dependent decisions or multiple saves               | Model explicit stages and transitions. Preserve progress, loaded state, and a recovery path after partial success.                                |

Place actions with their scope. A collection action belongs in the page
toolbar. A record action belongs in the row, inspector, or detail header.
Use a selection bar for bulk work. Keep the next common permitted action
visible. A menu works for secondary actions. Place a destructive action
away from the default path and use a specific label such as **Archive order**.

## Trace the execution path

1. Find the rendered trigger and the resolver that places it. Check the
   action definition, command handler or mutation, and route overrides.
   Search for the action in the list, inspector, and detail to find every
   consumer before changing shared behavior.
2. Identify actor permission and record eligibility. Visibility answers
   whether the trigger is shown. Enabled state answers whether the current
   record can transition. The server enforces both authorization and state
   rules independently of the UI. Explain disabled controls when the actor
   can resolve the reason. Handle a state change that occurs after opening.
3. Bind the record ID and input to the adapter or supported command. For
   transitions use a version or precondition when the API supports it.
   Derive the input or payload once. For destructive actions, show what
   changes and the scope when opening confirmation.
4. Prevent accidental repeated submissions while pending. Keep the user's
   input on recoverable failures, distinguish field errors from operation
   errors, and restore optimistic state when a write fails. Retry only
   when the API contract makes that safe.
5. Refresh the affected detail, list, inspector, summaries, and related
   records. On success, close or navigate according to the action's normal
   flow and restore useful focus. For deletion, go to a valid destination.
   After partial bulk completion, refresh succeeded records and give the
   user a clear way to handle remaining records.

## Action edit map

| Change                                      | Start with                                    | Check next                                                                                       |
| ------------------------------------------- | --------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| Move an action from a row menu to detail    | Placement config and detail header            | Same operation, record ID, permissions, labels, and completion behavior.                         |
| Add a reason or confirmation                | Form or confirmation definition, then adapter | Matching client and server validation. Cancel keeps state. Failed submission retains the reason. |
| Add a transition or restrict who can run it | Domain eligibility and API, then the trigger  | Allowed actor, denied actor, stale record, and direct request.                                   |
| Change completion behavior                  | Mutation callback and query keys              | Reload of list and detail shows the saved result. Back and focus go to the expected place.       |

## Worked example

Add **Assign owner** to an order detail page. Resolve the permitted candidates
for that order, store the selected owner's ID, and submit through the assignment
endpoint. If the order changes while the dialog is open, explain the conflict
and reload the record. On success, refresh the detail, assigned-order lists,
and counts whose scope changed. Check the action on an eligible and ineligible
record, under allowed and denied roles, and with a failed request.

## Loopo action integration

Use the shared `@repo/actions` renderer/executor and named handlers assembled
through `createActionHandlers` (or the capability's current equivalent). Keep
action definitions JSON safe. Projects demonstrates `createProjectBulkHandlers`;
verify the final registry names and permissions in each app. A schema handler
name without a registered implementation is not an executable action.

Use the existing `ActionConfirmation` and Loopo `AlertDialog` composition.
Match title, consequence, semantic tone, pending state, cancel, and confirm
label to the operation. Keep errors recoverable and focus in the correct
surface. Do not create per-page confirmation modals for normal commands.

Selection bars retain stable geometry during fetching. Center table action
headers/cells, keep card action icons aligned with selection, and isolate
events from row/card inspection. A view action opens its surface immediately
and loads through the resource-view controller; it is read-only and must not
be sent through a mutation executor.

## Demo action patterns (BRD demo)

- **A pure guard per state.** `availableDemoActions(moduleId, record)` in
  `demo-data.ts` maps a type and status to the allowed action IDs and checks
  record data (for example, settle requires a confirmed payment). Every surface
  (row, inspector bar, record header, board card, finance queue) asks this
  function. An action that is not allowed is not drawn, and the finance page
  says why it is missing (`unavailableActionReason`).
- **The store enforces the same rules.** `requiresReason` on an action is
  checked again in the command, which throws "A reason is required". Workflow
  policy and validation live in the data or command module, never in route
  modules.
- **Input before a command.** An action with `requiresReason`, or one listed in
  `ACTIONS_WITH_INPUT`, opens a `Dialog`. It shows a summary of the record
  (title, ID, owner, the relevant amount, the last digits of a bank account)
  above a one-field `SchemaFormWorkspace`. A `workflowFields` table picks that
  field: a reply, a transfer or receipt reference, or a reason. The demo builds
  this dialog itself because of the summary; for a plain form use
  `SchemaFormDialog`. Show errors inside the dialog and show success as a toast.
- **Keep closing overlays mounted.** Pass `open={Boolean(pending)}` and read the
  content from `useLastValue(pending)` (`@repo/ui/lib/use-last-value`), so
  the exit animation keeps its text.
- **Destructive actions.** Delete uses an `AlertDialog` that names the
  consequence and notes that the change is recorded in the audit log.
- **Decisions that need evidence.** Approval in the review inbox is enabled only
  after "I checked the evidence" is ticked. Rejection needs a non-empty reason,
  which quick chips can fill. A short submit lock prevents a double commit.
  There is no single-key approve shortcut, and shortcuts are ignored while the
  user is typing or an overlay is open. After a decision, the tick resets, the
  next item is selected and an `aria-live` message is announced. A stage board
  card does not offer Approve, because the evidence is in the inbox.
  See [workflow pages](workflow-pages.md).
