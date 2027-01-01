# Changelog

All notable changes to the Expense Tracker (`index.html` / `Code.gs`) are documented here, newest first.

## [2027-01-02] — Dynamic Masthead, Billers, Insurance Lifecycle, Spend Tags, People/Merchants, SVG Bubbles & % Allocations

**Files updated:** `index.html` (no changes to `Code.gs`)

### Added
- Dynamic masthead (`Expense`, `Income`, and full-width **Period Net** `Balance` with `% retained`), initialized on unlock to the current period with `MMM-YY` / `Since MMM-YY` corner stamps.
- Self-learning **`Biller`** dropdown for `Bills & Utilities` plus **`Bills by Biller`** Dashboard card (`Amount`, `% of bills`, `Last Paid`, single-month `MoM`, and `% of income` on total).
- **`Insurance`** category (added to `EXPENSE_CATS` and `NEEDS_CATS`), self-learning **`Insurer / Policy`** dropdown, first-entry optional setup (`Payments / Year`, `Balance Premiums`, `Cycle Start Date`), encrypted `POL-...` metadata rows, cycle-start accrual & next-year carry-forward, inline **`Continue` / `Stop / Ended`** continuation prompt with **`Ended policies → Reactivate`** undo, and responsive **`Insurance Summary`** card (follows `FY`/`CY` toggle below `600px`; shows both together at `≥ 600px`).
- Manual 3-way **`Need` | `Want` | `Impulse`** spend tag (auto-defaulted, quiet on giving & non-operating types, legacy fallback to `NEEDS_CATS`), 3-segment bar with `% of spend` and `% of income`, and `Curb & Invest` focused on `Impulse` and `Want`.
- **`Merchant` | `Person`** toggle on `Expense` entries and **`People vs. Merchants`** Dashboard card with txn counts, `%` shares, and tap-to-expand edit rows (giving excluded from counts).
- **`Bubbles | List`** toggle inside full-width **`Vendor-wise Spend (Top 10)`**: inline SVG Top-5 area-scaled bubble cluster in a muted palette, tap-to-inspect entries, and uniform masked circles in Private Mode.
- **`Phone Banking`** option under `Payment Mode` and **`Duplicate as New`** button inside the Edit screen.
- Dashboard `%` allocations across `Masthead`, `GAR Report` (`Spent + Invested + Unallocated = 100%` strip), `Spend by Category` (including plain `% inc` on giving rows to reconcile with `GAR`), `Bank Balances`, `Credit Cards` (2+ cards), `Investments`, `Reimbursements`, `Subscriptions`, `Payment Mode`, `Top 5 Spends`, `Overall Spend`, and `Tax Helper` effective rate.

### Changed
- Removed hardcoded username defaults and `<datalist>` quick-pick suggestions from `index.html`; users enter their username manually on unlock.
- Hid `customCategory` until `Other` is selected (matching bank, broker, card, biller, and insurer inputs).
- Extended Search and CSV Export to include `biller`, `insurer`, `spendClass`, `payeeType`, `cycleStart`, `paymentsPerYear`, and `totalPlanned`; filtered `POL-...` rows out of balances, Recent Entries, Search, and CSV Export.
- Added `csvCell()` quoting across CSV exports.

## [2027-01-01] — Expandable Bank Balance Drill-Down & Input Fixes

**Files updated:** `index.html` (no changes to `Code.gs`)

### Added
- Tap-to-expand breakdown inside the `Bank Balances` Dashboard card showing `Open` / `Period` (or `Activity`) / `Close` reconciliation, all contributing entries with `Opening`, `Prior`, and `legacy CC` tags, and a notice when entries fall outside the active period.
- Tapping an entry in the expanded bank drawer (or its `Edit` pill) opens it in `Quick Entry` and returns straight back to the expanded bank row on save, delete, or cancel with a short confirmation banner.

### Changed
- Respected `Private Mode` inside the expanded bank drawer (amounts masked as `₹••••` with `+`/`-` signs suppressed).
- Deduplicated bank names case-insensitively and trimmed whitespace across `getKnownBanks()`, `ensureBank()`, and `startEdit()`.
- Switched `Recent Entries` and bank drawer edit handlers to `data-ref` / `data-bank` attributes to avoid inline quote-escaping issues.

### Fixed
- Replaced naive `line.split(',')` CSV parsing with quote-aware splitting (`splitCsvLine`) and comma/rupee-safe amount parsing (`parseCsvAmount`) so formatted CSV numbers are not truncated.
- Consolidated the fallback `else` branch in `computeBalances()` into a single signed `netDelta` call per entry.

## [2026-12-31] — Type-Specific Categories & Quiet Giving Handling

**Files updated:** `index.html` (no changes to `Code.gs`)

### Added
- Separate category lists for `Expense` (`Food & Dining`, `Commute & Fuel`, `Groceries`, `Bills & Utilities`, `Subscriptions`, `Family & Kids`, `Shopping`, `Tithe / Giving`, `Other`) and `Income` (`Salary / Bonus`, `Side Hustle`, `Gift`, `Interest / Dividend`, `Other`).
- Dynamic field labels (`Expense Category` vs. `Income Category`), custom-category placeholder text, and type-specific `Notes / Vendor` hints.

### Changed
- Switching between `Expense` and `Income` resets the category selector to avoid stale cross-type values.
- Giving categories (`tithe`, `tithing`, `offering`, `charity`, `donation`, `giving`, `zakat`, `daan`) remain loggable, searchable, and CSV-exportable without adding a Dashboard tracker.
- Excluded giving categories from `Needs vs. Wants` ("Wants"), `Curb & Invest Suggestions`, and `Spend Leaks` (small-ticket & weekend checks).
- Styled giving categories in neutral slate (`--muted`) on `Spend by Category` bars and neutral text on `Category-wise Comparison` MoM deltas instead of red/amber alert states.

### Fixed / Compatibility
- Editing older entries whose saved category is absent from the current type's list now selects `Other` and preserves the original label inside the custom input box.

---

## [Backfill] — Credit Card Support Across All Outgoing Types & Form Cleanup

**Files updated:** `index.html` (no changes to `Code.gs`)

### Added
- Extended `Payment Mode = Credit Card` support to `Reimbursable Expense` and `Investment` (decoupled Payment Mode from Category; disabled `Credit Card` mode for `Income`).
- Added a `Total` row to `Credit Cards (Bills Due)` when tracking 2 or more cards (`Open`, `Charged`, `Paid`, `Due`).
- Added a `Charged split` summary line (`Personal` / `Reimbursable` / `Investment`) on the `Credit Cards (Bills Due)` card whenever reimbursable or investment card charges are present.

### Changed
- Removed the `Bank / Account` field completely from view when `Payment Mode = Credit Card` or `Opening Balance → Credit Card / Bill Due` is selected, expanding `Amount (₹)` full-width above the card selector.
- Every card added via `Opening Balance → Credit Card / Bill Due` (or past entries) auto-populates alphabetically and deduplicated case-insensitively across `Expense`, `Reimbursable Expense`, `Investment`, and `Card Settlement`.

### Fixed
- Added HTML escaping (`escHtml`) for rendered names and notes containing special characters (`&`, quotes, apostrophes).

---

## [Backfill] — Credit Card Bill Tracking & Opening Liabilities

**Files updated:** `index.html` (no changes to `Code.gs`)

### Added
- `Opening Balance → Credit Card / Bill Due` to record prior unpaid card bills as liabilities without counting them as bank cash, `Cash Runway`, or operating expenses.
- Per-card `Expense` routing when `Payment Mode = Credit Card` via a dynamic `Credit Card` dropdown, building onto that card's due while still updating category spend, `GAR`, and `MoM` totals without deducting from any bank.
- Linked `Card Settlement` (`From Bank` → `To Credit Card`) to reduce both the paying bank balance and the target card's pending due in one entry.
- `Credit Cards (Bills Due)` Dashboard card showing `Open`, `Charged`, `Paid`, and `Due` per card alongside a `Net Liquid (Bank Cash − Total Due)` line.
- Added `Credit Card` to transaction search and CSV export columns.

### Compatibility
- Pre-update `Credit Card` expenses without a saved card name continue deducting from their original bank so historical balances don't shift (editable anytime to attach a card).

---

## [Backfill] — Private Mode Toggle Repositioned to Tabs Row

**Files updated:** `index.html` (no changes to `Code.gs`)

### Changed
- Moved the Private Mode eye toggle out of the header (next to `Lock Vault`) to a compact `42px` icon button at the right end of the tabs row (`Quick Entry` | `Import` | `Dashboard` | eye icon) to prevent accidental vault locks and avoid colliding with Netlify's bottom-right badge on fallback.
- Styled active hidden state in Deep Slate Navy (`--navy`) to contrast against the Accent Blue active tab; kept `aria-pressed`, `aria-label`, and tooltip text.

---

## [Backfill] — Private Mode (Hidden by Default on Unlock)

**Files updated:** `index.html` (no changes to `Code.gs`)

### Added
- `Private Mode` toggle defaulting to **ON** on every vault unlock so no numbers flash on screen.
- Masks rupee totals (`₹••••`), percentages (`••%`), MoM deltas, cash runway months, and 6-month chart labels across top summary cards, `Recent Entries`, `Import` staging rows, and every `Dashboard` card while keeping `Quick Entry` usable.

---

## [Backfill] — Cascading FY / CY → Year → Period Slicer

**Files updated:** `index.html` (no changes to `Code.gs`)

### Added
- `FY (Apr–Mar)` / `CY (Jan–Dec)` basis toggle persisted in `localStorage`.
- Cascading `Year` (`All Time` plus years containing data) and `Period` (`Full Year`, `H1`/`H2`, `Q1–Q4`, and months within the chosen year—capped at 19 options max regardless of how many years of data accrue).

### Fixed / Preserved
- Kept the `Tax Helper` card anchored to the Indian Financial Year even when browsing the Dashboard in `CY` mode.

---

## [Baseline] — Initial Single-File App & Encrypted Backend

**Files:** `index.html`, `Code.gs`

- Client-side Web Crypto (`AES-256-GCM`, v2 once-per-login derived key with backward-compatible v1 decrypt) communicating with Google Sheets via Google Apps Script API token auth and per-user tabs.
- Bank balances, investments & broker sub-breakdowns, realized P&L / `Tax Helper`, official reimbursements, `Needs vs. Wants` & emergency runway, `Curb & Invest Suggestions`, `Spend Leaks`, `GAR Report`, `MoM` comparisons, 6-month cash flow bar chart, GPay PDF / CSV import with `±2` day duplicate detection, entry edit/delete, search, and local CSV export.
