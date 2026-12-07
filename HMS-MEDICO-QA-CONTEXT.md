# HMS Medico QA context from the ShopLedger workshop

## Scope and evidence

Use this file when planning the first HMS Medico investigation. The workshop contains two exercises. In ShopLedger, participants choose an existing ticket, map the code, record current behavior, and test a fix. In HMS Medico, participants investigate the live student app with Codex and document reproducible behavior. ShopLedger provides worked examples of how to establish an expectation, choose a comparison, and measure the result. Each HMS Medico finding needs its own evidence. [Workshop](https://codex-workshop.aridwave8.chatgpt.site/) · [HMS Medico](https://hms-medico-77w5.vercel.app/)

Reviewed all 22 tracked files on ShopLedger main at commit `68c85a9`, the nine commit subjects, and the three open issue descriptions. The numerical checks below ran directly against the repository's JavaScript modules and supplied JSON data in a temporary checkout. Changes to test objects existed only in memory. This gives module-level evidence. The follow-up audit below also exercised the HTTP routes. Browser rendering was traced in source. HMS Medico testing remains pending. [Pinned source tree](https://github.com/JayanGupta/ShopLedger/tree/68c85a9e1cb97c470b4bfd9d1a3f99488cec8639)

## Parent GitHub audit · 7 December 2026

### Which workshop governs which task?

The homepage listed in the parent GitHub repository opens **How to work with codex?**, a ShopLedger workshop. Its final slide configuration combines the code exercise into two steps. First explain the order flow and diagram the verified architecture. Then capture current behavior, reproduce the ticket in a temporary copy, write a failing regression test, make a scoped fix, and rerun the checks. Earlier versions of the slide definitions are still present in the page source, including a pull-request checkpoint that the final configuration removes. This explains why searching the raw page for “checkpoint” can give contradictory instructions. The separately supplied **Prerequisites to Bug Bounty** deck identifies HMS Medico, the report length and the screenshot requirement. Use that deck for submission decisions. [Parent workshop](https://codex-workshop-jayan.radiantbuffalo1.chatgpt.site/) · [HMS Medico challenge deck](https://codex-workshop.aridwave8.chatgpt.site/)

Ticket numbers also depend on the source. The parent workshop picker orders its choices as **invoice, history/Khata, stock**. GitHub numbers the issues **#1 invoice, #2 stock, #3 history/Khata**. Match on the behavior and module name when following references. For example, PR #4 calls inventory “Ticket 3,” while GitHub issue #3 concerns history and settlements. [Issues](https://github.com/JayanGupta/ShopLedger/issues) · [PR #4](https://github.com/JayanGupta/ShopLedger/pull/4)

### What GitHub actually contains

| Surface | Coverage and result |
|---|---|
| Published source | One branch, main, nine commits, 22 tracked paths at the reviewed head, zero tags and zero releases. The parent tree contains no README, AGENTS.md, architecture SVG or test directory. The package test command is a placeholder. |
| Issues and discussion | Read the three issue bodies. The repository-wide conversation-comment listing returned 13 comments, all on PRs. The inline review-comment listing returned zero. No milestones were listed. GitHub Discussions was disabled. The wiki URL returned the repository landing page. |
| Pull requests | Retrieved paginated metadata for all 476 PRs and fetched all 476 public PR heads. All targeted main and had a merge base with it. At collection time 457 were open and 19 closed, with zero marked merged. Compared changed paths for each head against its merge base. |
| Contributions | 470 PRs changed a test- or spec-named path. 424 changed AGENTS.md, 423 changed docs/architecture.svg, and 360 changed test/invoice.test.js. Module counts overlap: 370 changed lib/invoice.js, 85 lib/inventory.js, 67 lib/ledger.js and 62 lib/dates.js. These are counts of submissions touching a path, not independent confirmations of a bug. |
| Automation | The Actions API listed one dynamic Copilot review workflow. The main tree contains no tracked CI workflow or parent regression suite. |
| Depth of PR review | Changed-file coverage includes every fetched PR. Detailed test reading sampled #4, #5 and #7. The audit did not execute contributor code or inspect every patch line, review approval, external fork, or historical CI run. |

[Parent source](https://github.com/JayanGupta/ShopLedger/tree/68c85a9) · [Commit history](https://github.com/JayanGupta/ShopLedger/commits/main/) · [All pull requests](https://github.com/JayanGupta/ShopLedger/pulls?q=is%3Apr)

### Where the behavior entered the history

| Commit | Evidence from the changes |
|---|---|
| 93a89c3 | Introduced configuration, JSON storage, date formatting and package metadata. The commit subject mentions an orders API, but its file list contains no HTTP router. |
| 3a5cdfc | Added the seed data, flat-rate pricing and the initial physical stock check. The original comparison accepted an order equal to available stock. |
| c3605f1 | Added server wiring, catalog and order routes, and the order module. The route code already referred to later components, so an early snapshot should not be assumed runnable. |
| f6c7d17 | Introduced the three public frontend files in their final main-branch form. Visible UI text can predate the backend implementation it describes. |
| a0a6fa0 | Replaced the physical-stock comparison with a sellable-stock check that rejects equality. Also introduced the quote-release helper that later cancellation code reused. |
| cfc7803 | Updated checkout to use item-specific taxes, capped discounts and allocation across lines. The eight stored order totals and taxes agree with this checkout calculation when recalculated on main. |
| 49e3bc0 | Added credit settlement, cancellation and filtered order listing. The listing already called the date normalization helper that arrived in the following commit. |
| 242e9ed | Added the date helper, report routes and dashboard calculation. Day-first strings remained the comparison keys. |
| 68c85a9 | Introduced the independent invoice calculation, expanded reconciliation and mounted the customer and report routers. The invoice and audit share the invoice calculator. |

### What the running parent app returned

Ran the main snapshot on loopback with Express 4.22.3 and body-parser 1.20.9 against an expendable copy of its seed. Each observation below came through an ordinary app HTTP route. The final account read went back through the store after the write.

| Check | Observation |
|---|---|
| Reconciliation and printable invoice | The audit checked 8 orders, flagged 7, and summed absolute total discrepancies to ₹612.01. The printable HTML for #1002 contained ₹1,083.24. Independently running current checkout pricing against all eight seed orders reproduced every stored tax and total. |
| January filter | The January 2022 query returned IDs 1004, 1001, 1006, 1008, 1003, 1002, 1007, 1005 in that order. Five were outside the selected month. |
| Exact stock | An ordinary order for one unit of ghee returned HTTP 409 while the message reported one sellable unit. |
| Cancellation | Cancelling #1007 updated the status. A fresh catalog request returned identical physical and reserved quantities for both products. A second cancellation returned HTTP 400. Duplicate cancellation protection worked even though stock restoration failed. |
| Settlement | The ₹500 form-shaped payment returned HTTP 201. A separate customer-list request returned −₹1,198,067.99 due. Both the success response and the incorrect balance can therefore occur in the same successful transaction. |

### Which contributor checks transfer to HMS Medico?

- PR #4 compares physical and reserved stock before checkout, after checkout, after cancellation and after a second cancellation. For a reversible workflow on an authorized fictional fixture, capture each user-visible state and check the quantity that should stay constant as well as the one that should change. [Inventory tests](https://github.com/JayanGupta/ShopLedger/pull/4/files)
- PR #5 separates mixed-rate, percentage-cap and flat-discount cases. PR #7 pairs hard-coded expected amounts with comparisons against checkout and tests cross-year ordering separately from a January date filter. For medical billing or appointment lists, derive a small expected total or expected row set independently before comparing two screens. [Invoice tests](https://github.com/JayanGupta/ShopLedger/pull/5/files) · [Cross-ticket tests](https://github.com/JayanGupta/ShopLedger/pull/7/files)
- The parent dashboard counts pending orders in revenue and excludes cancelled orders from reconciliation. Two totals can differ legitimately when their populations differ. Before recording an HMS discrepancy, match the record, status, date window and meaning of each displayed number. [Parent reporting logic](https://github.com/JayanGupta/ShopLedger/blob/68c85a9/lib/reports.js)

## Macro view · follow one transaction

A shop operator selects products in the POS. The browser previews the bill, and the server independently resolves the catalog prices and checks stock, coupons, and any credit limit. Successful checkout reduces physical stock, charges the customer’s credit account when applicable, and saves the order, its line items, totals, and an audit entry together in a JSON file. Order History reads the saved totals. The printable invoice calculates figures again. The GST audit compares those two views. This makes a single order ID the most useful starting point for investigating a disagreement.

The history explains how disagreement became possible. The early app used flat GST. Later commits added reservations, HSN-based tax rates and capped discounts, then credit accounts and cancellation. Date filtering and reports followed. The printable invoice arrived last. In a new app, inspect the points where an established workflow gains a second representation, a filter, or a reversal. The app’s own labels and requirements decide what counts as correct.

## Micro view · every tracked file and its role

| File | What to look here for |
|---|---|
| `.gitignore` | Excludes dependencies, backups and temporary database files. The seed database itself is tracked. |
| `package.json` | ShopLedger 0.8.4, Express and body-parser. The start script launches the server. The test script is a placeholder that exits with failure. |
| `server.js` | Serves the browser app, mounts four API routers and exposes the printable invoice for an order ID. |
| `config.js` | Central source for shop defaults, HSN rates, coupon thresholds and caps, and inventory settings. |
| `data/db.json` | Baseline with 12 products, 5 customers, 8 orders, 4 settlements and 4 audit entries. Dates span December 2021 through March 2022. |
| `public/index.html` | Four operator tabs and their promises. History explicitly promises newest first. Inventory distinguishes physical, reserved and sellable quantities. |
| `public/css/style.css` | Styles stock, audit and order-status badges, feedback and responsive layouts. Badge text and underlying quantities give stronger evidence than color alone. |
| `public/js/app.js` | Collects form values, requests previews, sends checkout and settlement data, and refreshes views. A number input’s settlement value leaves the browser as a string. |
| `routes/products.js` | Exposes the product list with derived sellable quantity and GST percentage, search and category filtering, and active coupons. |
| `routes/orders.js` | Lists, retrieves, places and cancels orders. Placement builds lines from catalog data and saves product identity as `id` together with HSN, price and quantity. |
| `routes/customers.js` | Lists accounts and recent settlements. Passes the submitted amount to the ledger, then writes the settlement and audit entry on success. |
| `routes/reports.js` | Serves dashboard and reconciliation reports, catalog-based cart previews, and a restricted data export. Preview and checkout share pricing logic. |
| `lib/store.js` | Reads and writes the whole JSON snapshot, fills missing collections and counters, and retains the latest 100 audit entries. |
| `lib/coupons.js` | Normalizes codes, checks active status and minimum subtotal, and computes bounded discounts. |
| `lib/tax.js` | Resolves an explicit numeric GST rate, then an HSN match, then a fallback. Splits tax into rounded central and state amounts. |
| `lib/pricing.js` | Allocates the discount proportionally, rounds taxable values and tax per line, and produces checkout totals. |
| `lib/invoice.js` | Independently recalculates rates, discounts and totals for the print view and displays a ledger discrepancy notice. |
| `lib/reports.js` | Aggregates dashboard metrics and compares tax and total per active order. Cancelled orders are excluded from reconciliation. |
| `lib/inventory.js` | Calculates sellable stock, checks quantities, deducts physical stock, releases quote reservations and summarizes stock health. |
| `lib/orders.js` | Creates order snapshots, filters and sorts history, marks cancellation and invokes stock and credit reversal helpers. |
| `lib/dates.js` | Formats local dates, converts date-picker values to day-first text, and calculates fiscal years. |
| `lib/ledger.js` | Calculates balances, checks available credit, reverses order debits and records settlements. |

## Nano view · five behaviors behind three tickets

| Behavior | What the code does | Evidence and comparison |
|---|---|---|
| Invoice disagrees with checkout | Checkout uses each line’s HSN and discounts the taxable base before GST. The invoice looks for a line-level GST rate absent from these orders, defaults to 18%, and applies percentage discounts to subtotal plus tax without the cap. | Reconciliation flagged 7 of 8. For #1002, ₹1,020 less ₹102 leaves ₹918. At 5% GST the charge is ₹963.90. The invoice computes ₹183.60 tax and ₹120.36 discount, totalling ₹1,083.24. #1008 agrees at ₹590 because both items attract 18% and there is no coupon. #1004 exercises the ₹150 discount cap. [Issue 1](https://github.com/JayanGupta/ShopLedger/issues/1) |
| Last sellable unit rejected | Sellable units equal physical minus reserved, floored at zero. The stock check rejects quantity greater than **or equal to** sellable. | Both one-unit checks failed. Ghee has 1 physical and 0 reserved. Chilli powder has 4 physical and 3 reserved. The two stock arrangements produce the same boundary of 1. [Issue 2](https://github.com/JayanGupta/ShopLedger/issues/2) |
| Cancellation succeeds while stock stays flat | Checkout deducts physical stock. Cancellation calls a quote-release helper that looks up `productId` on order lines carrying `id`. Even with a successful lookup, that helper reduces reserved units. Restoring a sale requires increasing physical stock while preserving independent reservations. | Cancelling #1007 in memory marked it cancelled. Ghee stayed at 1 physical and 0 reserved. Oil stayed at 22 physical and 4 reserved. Each order line had quantity 2. A status change alone misses the inventory outcome. [Issue 2](https://github.com/JayanGupta/ShopLedger/issues/2) |
| Order history sorts and filters by day first | The HTML date picker supplies year-first values. The date helper converts them to day-first strings and the order module compares them lexically. Sorting uses the raw date strings. | January 1–31, 2022 returned all eight orders. The seed contains exactly three January orders, #1004, #1003 and #1002 in descending chronology. #1001 belongs to the preceding December. [Issue 3](https://github.com/JayanGupta/ShopLedger/issues/3) |
| Payment receipt and cumulative balance diverge | The form and route preserve the amount as text. The ledger adds that text to the prior numeric total before converting the receipt amount to a number. The receipt can therefore look correct while the balance is wrong. | The seed customer starts at ₹1,232.01 due. A ₹500 payment should leave ₹732.01. Passing the form value through the ledger produced −₹1,198,067.99. Prior settled amount 1200 plus text “500” becomes “1200500”. [Issue 3](https://github.com/JayanGupta/ShopLedger/issues/3) |

Two evidence traps recur. The audit and print view both call the same invoice calculator, so agreement between them is one calculation seen twice. Use the saved charge and independent arithmetic to check it. Likewise, a successful cancellation and the browser’s success message both reflect the status update. Read the affected stock quantity to learn whether the promised reversal happened.

## Apply the method to HMS Medico

**First investigation — appointment navigation.** The workshop app previously showed a student workspace with **Book appointment** on Overview and **Appointments** in the sidebar. The action label supports a narrow expectation: it should be possible to reach the start of booking. A landing page with a working booking action satisfies that expectation. Recheck the current labels before recording results. [App](https://hms-medico-77w5.vercel.app/)

1. Start at Overview. Record the visible role, action label and expected destination or capability. Follow **Book appointment**, let the view finish loading, and record the destination and whether booking can begin.
2. From the same starting state, use **Appointments** in the sidebar. Hold the session, role and other conditions constant. A difference can localize a navigation problem. If both routes reach the same usable booking screen, record a pass.
3. For a discrepancy, repeat the original action in a fresh session with the same visible role. Check whether loading, a filter, instructions or an intentional intermediate screen explains it. Count attempts and outcomes. Capture the smallest readable evidence that establishes the behavior.
4. If booking navigation passes, choose one follow-up below based on controls actually visible. Use fictional data for input. Prefer read-only checks on this shared deployment. Record-level writes need a suitable workshop test record and a known way to manage it.

| Follow-up candidate | Expectation to establish first | One-variable comparison |
|---|---|---|
| Appointment date filtering | The UI identifies which date is filtered and the relevant timezone or range convention is clear. | Keep the same list and other filters. Move one date boundary across a known fixture date and check which rows enter or leave. |
| Billing summary versus detail | Both views refer to the same bill, status, currency, and definition of total. | Change only the view. Reconcile visible line amounts, discounts and rounding. Separate amount billed from balance outstanding. |
| Directory search and reset | The search field or help text identifies a supported search key, and a fictional fixture is visible in the directory. | Hold the view fixed, search for the known value, then clear the query and compare with the baseline. |

**Evidence threshold.** Keep the observed page, expected result and source, starting state, exact actions, actual result, repeat count, one-variable control and evidence reference together. Record plausible alternatives and what ruled them out. A reload demonstrates what the app displays after reload. A database claim requires separate evidence. Keep uncertain observations in working notes. Use the iDempiere handoff’s fresh-session and control checks as our QA method.

**Workshop deliverable.** Investigate with Codex only. Write verified HMS Medico findings in a combined 200–250 words in `report.md`. Include the affected page, steps, expected and actual behavior. Check the word count, display the entire report in Codex, and capture a readable screenshot of that output. The form takes the report and screenshot. If the investigation yields only passes or inconclusive observations, record that outcome without inventing a finding. [Workshop](https://codex-workshop.aridwave8.chatgpt.site/) · [Challenge submission](https://forms.gle/7aQcAtcHZCccSFuz9)
