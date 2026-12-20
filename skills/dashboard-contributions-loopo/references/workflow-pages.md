# Workflow pages

Use this guide when a task needs its own page instead of the shared list,
form or detail view. The BRD administration demo
(`apps/dashboard/src/features/demo/`, where present) has four such pages. Treat
them as patterns and check the current files before copying.

## When a page is warranted

Use the shared list when people browse, filter and edit records. A custom page is
justified when it serves one of these jobs:

| Job                      | Demo page                             | Rules module             |
| ------------------------ | ------------------------------------- | ------------------------ |
| Decide a queue of items  | Review inbox (`/demo/reviews`)        | `demo-queue.ts`          |
| Follow items by stage    | Auctions board (`/demo/auctions`)     | `demo-auction-stages.ts` |
| Record and explain money | Finance and payouts (`/demo/finance`) | `demo-finance.ts`        |
| Configure and compare    | Settings (`/demo/settings`)           | `demo-readiness.ts`      |

Keep a link back to the shared list where it still helps. The board's
`?layout=table` opens the ordinary list.

## Structure every workflow page the same way

1. **A rules module without UI, with its own test.** It holds ordering,
   grouping, eligibility, totals and the next item after a decision. Examples are
   `reviewQueue`, `filterAndSortQueue`, `nextSelectedAfterDecision`,
   `groupAuctions`, `payoutQueue` and `sectionReadiness`. The page only draws
   the results.
2. **One function per figure.** Every page that shows a figure calls the same
   function and never filters the records again. Examples are
   `awaitingBuyerDeposits`, `payoutQueue`, `platformRevenue`, `cashReport`,
   `settlementSplit` and `withdrawalBreakdown`. The record lead and the finance
   inspector share the split functions. Documentation can name functions that
   no longer exist, so grep before you quote one.
3. **An address for the state.** The route's `validateSearch` accepts the
   selected item (`?selected=`) and the layout (`?layout=table`). The inbox
   re-syncs when `selected` changes and resets the evidence tick, the reject
   state and the error. Clicks inside the page do not write to the URL. The
   board and list views are switched by links.
4. **A matching skeleton.** Register the page's skeleton in
   `demoPageSkeleton(pathname, search)` and change it whenever the layout
   changes.
5. **Bilingual and RTL from the start.** Sheets open on the reading side. Use
   Western numerals and the shared formatters.

## Page notes

- **Review inbox.** The queue gathers items waiting for review from several
  modules, oldest first, with a highest-value-first option and stable tie
  breakers. The evidence panel switches by type. For the decision rules, see
  [actions](actions-and-workflows.md#demo-action-patterns-brd-demo).
  Overview links open an item with `?selected=` and never decide anything.
- **Stage board.** A status maps to a stage, and the stages have a fixed column
  order. Each column is sorted by the date that matters for that stage and shows
  its total; a column whose total would mislead (Declined) shows none. A card
  offers only the actions that belong to that stage.
- **Finance.** The queue lists due transfers with the action each one allows.
  The inspector shows how every amount is worked out, using the same split
  functions as the record page. The page opens on an item whose breakdown is
  informative, so the explanation is visible immediately.
- **Settings.** Readiness checks return `{ pass, count, moduleId }`, where the
  module is the place to fix a failure. Confirm only risky toggles: hiding a
  live section, or opening a section that is not ready. A comparison table
  shows one row per rule and one column per section. Platform defaults apply
  to new records only.

## Verify

Test the rules module directly, including empty and boundary cases. In the
browser, open the page by its URL with each search value, use the keyboard,
and check RTL and narrow widths. After an action, the queue, the counts, the
record page and the overview should all agree.
