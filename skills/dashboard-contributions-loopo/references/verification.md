# Dashboard verification

Verify an API-backed change in two passes. Before implementing the UI, exercise
the affected API contract with curl and walk the current UI flow when it exists.
After implementation, exercise the changed flow in the browser and confirm
persisted results against the API. Cover every operation in scope, including
role-specific actions and the supported writing directions.

## Before implementation

Use an authorized local, demo, or staging environment and the roles the feature
supports. Use dedicated resettable records for writes. Read the API contract and
the current adapter first to find the real paths, method, content type, accepted
ID, and expected status and response. Open the matching screen in the browser
when one exists. Record the current entry point, visible states, and result.

| API operation                    | What to check with curl                                                                                                                                      |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| List or search                   | Response shape, IDs, search, filter, sort order, pagination, and totals. Check a known matching set, no matches, and a second page when applicable.          |
| Show                             | Read a known record, an unknown ID, and a record outside the actor's permitted scope where fixtures support it. Check fields used by the page and inspector. |
| Create                           | Submit the required values and verify the returned ID and defaults with a new detail read. Check a representative invalid body and its field errors.         |
| Update                           | Change one value, read it back, and confirm untouched data. Check supported clear and omit behavior, followed by a reread of an affected list or summary.    |
| Delete or archive                | Use a disposable fixture. Check the actual post-operation behavior through detail and list, including archived or soft-deleted states where applicable.      |
| Workflow or bulk action          | Check an allowed transition and an ineligible or denied transition. Verify affected records individually, including documented partial results.              |
| Options, uploads, and aggregates | Check remote search, paging and saved option lookup, upload response and retain/replace/remove semantics, or aggregate scope and units when affected.        |

For authenticated requests, use the project's approved credential setup. Keep
tokens, cookies, raw private responses, and credential files out of logs and
committed examples. For example, use a local curl config file that supplies
authentication without putting a token in the command. The following uses a
fictional staging contract. Set `DASHBOARD_API_BASE`, `DASHBOARD_CURL_CONFIG`
and `DASHBOARD_TEST_ID` for authorized fixtures and use the project's actual
query keys, update method, and payload filename.

```sh
curl --config "$DASHBOARD_CURL_CONFIG" --silent --show-error \
  --get "$DASHBOARD_API_BASE/orders" \
  --data-urlencode 'status=pending' --data-urlencode 'page=1' \
  --write-out '\nHTTP %{http_code}\n'

curl --config "$DASHBOARD_CURL_CONFIG" --silent --show-error \
  --request PATCH --json @update-fixture.json \
  "$DASHBOARD_API_BASE/orders/$DASHBOARD_TEST_ID" \
  --write-out '\nHTTP %{http_code}\n'

curl --config "$DASHBOARD_CURL_CONFIG" --silent --show-error \
  "$DASHBOARD_API_BASE/orders/$DASHBOARD_TEST_ID" \
  --write-out '\nHTTP %{http_code}\n'
```

Compare status and the relevant body fields with expectations. A successful
transport alone does not establish persistence or correct permissions. If a
required endpoint differs from the contract, resolve the discrepancy before
building the dependent UI. When credentials, safe fixtures, or the backend
are unavailable, continue with independently verifiable work and identify the
exact operations that still need evidence. Label fixture or mock results
accordingly.

## After implementation

Use the feature's normal navigation and controls in a running browser. Cover
direct URLs and a hard reload as well as normal navigation. Use network requests
to correlate UI actions with the API checks. Verify that selected identifiers,
query parameters, write payloads, and resulting records match the contract.

| Flow                   | What to exercise in the UI                                                                                                                                                                                                     |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| List and filters       | Search, filter, reset, sort, paginate, open a permitted row, and restore URL state. Check loading, no results, request failure, and retry.                                                                                     |
| Create and edit        | Enter values, exercise client and server validation, save, and reopen the record. Check existing defaults, clears, retained uploads, pending state, duplicate-submit prevention, and cancel or draft recovery where supported. |
| Detail and inspector   | Open directly and from a list. Confirm record identity, related data, links, missing states, permissions, and refresh after edits.                                                                                             |
| Actions and delete     | Use the normal trigger, cancel confirmation, complete it on a fixture, and verify feedback, navigation and cache refresh. Exercise denied, ineligible and recoverable failure states as supported.                             |
| Role and account scope | Exercise the appropriate permitted and denied roles. Check direct route and action access alongside visible controls and data.                                                                                                 |

After writes, reread the record with curl and check affected lists or summaries
when their state changed. Restore test fixtures using the project's procedure.
Run the relevant automated tests as a complement to these checks.

## RTL, icons, and accessibility

Exercise supported LTR and RTL locales at a representative wide and narrow
viewport. If the feature is intended to support RTL, verify the real RTL
locale and direction provider. Use translated labels and realistic long strings.

- Check page padding, table overflow, column order and alignment, pagination,
  filter chips, form errors, drawer placement, and keyboard focus. Scroll
  within wide tables without creating whole-page horizontal overflow.
- Check directional icons in context. Back and forward arrows, next and
  previous controls, and directional chevrons should follow the intended
  reading direction. Preserve fixed symbols such as search, add, check,
  delete, and brand marks. Check icons render in every state and that icon-only
  controls have accessible names. Decorative icons can be hidden from assistive
  technology.
- Confirm IDs, phone numbers, email addresses, signed values, dates and
  mixed-direction text remain readable and copy correctly. Keep direction
  overrides scoped to the value that needs them.
- Verify keyboard activation, visible focus, dialog focus return, textual
  status, and accessible error messages. Check that pending controls are inert
  and that the loaded UI fits the space reserved during loading.

## Record the outcome

For each in-scope operation record the environment and role, the sanitized
curl request and expected versus observed result, and the browser entry point,
locale, viewport, and outcome. Mark each check passed, failed, or unverified.
Identify unverified cases individually, including missing live API, browser,
role, or RTL evidence. Use automated checks and source review for the claims
they establish.

## App Starter commands and Loopo regressions

Use the Node requirement and pinned pnpm version from the current root
`package.json` (the baseline uses Node >=22 and pnpm 11.9.0). Run focused
`lint`, `typecheck`, tests, and build for affected packages/apps.
`pnpm check` is the full repository gate. Run `pnpm examples:check` after
schema changes, `pnpm boundaries:check` after imports or registration changes,
`pnpm docs:check` after Markdown changes, and `pnpm test:demo-api` when demo
contracts change. Use `pnpm exec vitest run ... --maxWorkers 1` for targeted
tests following the repository's current projects/configuration. Check
formatting and `git diff --check`. A documentation-only skill release does
not require rebuilding the unrelated application.

For list changes exercise apply/cancel/reopen/clear/reset, single versus multi
select, numeric slider/input agreement, date presets and custom same-day
ranges, date-only timezone boundaries, visible active tabs, count scope, URL
reload, stable refetch geometry, nested card actions, selection-mode clicks,
compact action widths, sort transitions, and reduced motion as relevant.
For forms check create/edit separately, split columns at narrow widths,
section navigation versus overlays, nested validation, repeater undo/reorder/
duplicate/min-max, and payloads without internal keys. Detail tabs must retain
visited state without content flicker and enforce data access independently
of visibility. Test both apps and EN/AR where the change is shared.

Run the project's Ingot `audit_ui` against touched UI if available, fix
findings, and state if the tool was unavailable. Static token/accessibility
checks supplement it; they do not prove a clean visual audit. No credentials
or MCP server setup are bundled with this skill.

## Checks for demo-style work

- **Local data.** The demo saves to browser storage under its own key. Use
  **Reset demo data** to restore the seed. Demo behavior is not evidence about
  an API, so report it as local.
- **Lists.** Load each linked URL (`?status=`, `?only[...]`, `?linked=`) and
  reload it. Check that the banner clears the link, that status tabs show only
  the statuses that occur, and that bulk actions refuse a selection with an
  ineligible record and change nothing.
- **Record pages.** No fact appears twice. A pending record shows its facts
  first. "View all" keeps `?related=` across Back, and "View all in the list"
  opens the same scope in the list. The inspector shows the same lead and
  collections as the full page.
- **Forms.** Saving an unchanged record changes nothing. Clearing a value saves
  an empty value. Locked fields refuse changes in both the form and the store.
  A draft is restored after a remount, discarded on request, dropped after a
  save or a status change, and kept after a failed save.
- **Analytics.** Invalid search values are dropped. A comparison is hidden when
  the earlier window is incomplete. A percentage change is hidden for small
  bases. Dated and current figures are labelled.
- **Tests.** Pure rules modules (`demo-*.test.ts`) cover sums, partitions,
  boundaries and eligibility. Page tests check that Arabic output has no Eastern
  Arabic digits. Run the dashboard's `typecheck`, `lint`, `test` and `build`,
  then `pnpm examples:check` for schema JSON and `pnpm docs:check` after
  Markdown changes.
- **Browser.** Check `/demo` and the touched pages in EN and AR, at desktop and
  narrow widths, in light and dark, with the keyboard, and with reduced motion.
