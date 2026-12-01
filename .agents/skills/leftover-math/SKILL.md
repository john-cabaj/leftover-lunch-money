---
name: leftover-math
description: Use when working with the widget's leftover-money math in index.js — computeLeftover, incomeInflow, inflow/outflow, budgeted categories, /summary uncategorized buckets, group mutual exclusion, or verifying the math against the mock API. Load before touching anything between function indexCategories( and function formatMoney(.
---

# Leftover Math

The widget's period leftover is computed in `index.js` by `computeLeftover` and its helpers (the block between `function indexCategories(` and `function formatMoney(`). This spec is authoritative — apply these rules before changing any of that code.

## Core equation

`computeLeftover` is `leftover = inflow − outflow`. Until the period ends, every budgeted row contributes its committed budget (plus overspend), matching the in-progress budget view. Once the period has ended, rollover rows keep that budget-based contribution while non-rollover rows contribute their actual activity, so only non-rollover underspend returns to the leftover. Overspending is still added on top.

## inflow

`inflow` is the period's income plus the `rollover_pool.budgeted_to_base` balance — together the general pool Lunch Money calls "budgetable" (this period's income plus money carried into it). While the period is in progress, `incomeInflow` applies Lunch Money's "max" budget-income option PER CATEGORY: for each counted income category, take `totals.budgeted` as the expected figure and `other_activity` + `recurring_activity` as the realized figure, and count the larger of the two. A category that overperforms its budget counts its full realized income; a budgeted-but-unreceived category still counts its full budget. Per-category (not a max of the two global sums) is what keeps an over-budget source from being masked by an under-budget one, and it lands exactly on the summary's own `totals.inflow.recurring_expected` (realized income + budgets still to arrive). Once the period has ended, an unmet budget is no longer income still to arrive, so each counted category contributes its realized activity only.

Income observes the same group/children mutual exclusion as outflow rows, and categories flagged `exclude_from_totals` (transfers, reimbursements, etc.) never count. The `totals.inflow` breakdown is not consulted — expected income is the income budget set for the period, not a projection of transactions still to come.

## outflow

`outflow` is every category row's `contribution` plus the summary's `totals.outflow.uncategorized` buckets (the two uncategorized columns summed via `OUTFLOW_FIELDS`).

A rollover category keeps the budget-based contribution: its budget normally, or budget plus overspend when `available` is negative. After the period ends, a non-rollover category contributes its activity, so its underspend remains leftover; while the period is in progress it uses the same budget-based contribution as a rollover row. An unbudgeted category also contributes its activity. Rows and the uncategorized buckets are summed with `sumBreakdownFields`.

Rollover is detected by `carryoverIds`: `available` exceeds `budgeted − activity`, meaning funds were carried into the period. For an ended period, a positive carry in the adjacent period's summary (next for `previous`, previous for `current`) proves rollover. A missing carry proves non-rollover only when the selected period ends positive; zero or negative balances do not carry forward even for rollover categories, so selected-period evidence still wins there. The selected summary is also the fallback for categories the adjacent summary omits. Explicit category metadata reporting `rollover_option: "same category"` also marks a row as rollover; `"available funds"` and `null` do not. The adjacent summary is a best-effort probe and may be absent; an in-progress period skips it entirely.

## Non-budget spending still drains the leftover

- Categories with no budget amount still appear in `/summary`'s category array with `budgeted: null`, so they contribute their activity.
- Categories flagged `exclude_from_budget` are omitted from that array unless the request passes `include_exclude_from_budgets: true` (the widget always does), so budget-excluded spending is still counted.
- Transactions with no category never appear in a category row at all; they only surface in the `totals.outflow.uncategorized` buckets.

## Categories dropped from the leftover

Only income and categories flagged `exclude_from_totals` are dropped. `exclude_from_budget` alone never excludes a category from outflow.

## Groups

Budgeted groups and budgeted children are mutually exclusive (`shouldCountEntry`): a group row counts only when it holds its own budget with no budgeted children; otherwise its children count individually.

## Recurring-planning is not used

Lunch Money's separate recurring-planning section is intentionally not leveraged: expected income is the income budget, and every spending commitment comes from a category's budget/activity — never from a recurring projection.

## Verifying against the mock API

- The widget file cannot be required directly because it evaluates Scriptable globals (e.g. `new Font`) at load. The leftover math between `function indexCategories(` and `function formatMoney(` can be extracted and run in plain Node against the mock API.
- Mock API (https://mock.lunchmoney.dev/v2): `/summary` returns varying data on every request and requires `start_date`/`end_date` (400 otherwise). Verify with relative invariants (e.g. outflow rows + uncategorized buckets = total outflow), not fixed expected numbers.

## Pinned as tests

The rules above are already executable: `test/pure-core.test.js` takes the real `computeLeftover` region straight from `index.js` by marker and pins the invariant arithmetic on a hand-built fixture (budgeted, in-progress budget-based rows, under-budget, over-budget, unbudgeted, rollover and non-rollover rows, `exclude_from_totals`, `exclude_from_budget`-only, group/child rows, and adjacent-period carryover) under `describe('computeLeftover')`, `describe('per-category income max …')`, and `describe('group / child mutual exclusion')`. When you change the math, run `node --test test/*.test.js` and keep those tests green — or update the fixture/assertions deliberately in the same change. The harness slices `index.js` by function-signature markers; keep the boundary comments and signatures intact (they are the slice anchors).