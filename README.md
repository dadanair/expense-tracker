# Private Expense Tracker

A mobile-friendly, single-file expense and personal finance tracker (`index.html`) backed by Google Sheets through a Google Apps Script web app (`Code.gs`). All entries are encrypted client-side in the browser before leaving the device.

See [`CHANGELOG.md`](./CHANGELOG.md) for the history of iterations and updates.

---

## Architecture & Privacy

- **Client-side encryption:** Uses the browser Web Crypto API (`AES-256-GCM`) with keys derived via `PBKDF2` (SHA-256, 100,000 iterations). The `v2:` format derives one key per login using a per-user vault salt, with backward-compatible decryption for earlier `v1` rows.
- **Zero-knowledge storage:** Passphrases are used only inside the browser and are not sent to Google. Google Sheets stores encrypted payloads organized into per-user tabs.
- **API gate:** Reading or writing rows requires the Apps Script API token in addition to the user passphrase.
- **Device-local settings:** Only the API token, selected tax slab, and `FY`/`CY` reporting preference are stored in browser `localStorage` (isolated per domain).
- **Private Mode:** Starts **ON** every time the vault unlocks, masking rupee amounts (`₹••••`), percentages (`••%`), deltas, cash runway, and chart labels. Toggle it with the eye button at the right end of the tabs row.

> **Public repository note:** This repository contains only the frontend interface (`index.html`) and documentation. Do not commit your Apps Script `/exec` URL if you prefer to keep it private, and never commit your API token, passphrase, statements, or exported CSVs.

---

## Features

### Entry Types
- **`Expense` & `Income`:** Separate, type-specific category lists (`Expense` includes `Food & Dining`, `Commute & Fuel`, `Groceries`, `Bills & Utilities`, `Subscriptions`, `Family & Kids`, `Shopping`, `Tithe / Giving`, `Other`; `Income` includes `Salary / Bonus`, `Side Hustle`, `Gift`, `Interest / Dividend`, `Other`).
- **Credit Card Charges:** `Payment Mode = Credit Card` works on `Expense`, `Reimbursable Expense`, and `Investment`. Choosing a card hides `Bank / Account` so charges accumulate under that card's due balance without reducing bank cash.
- **`Card Settlement`:** Links `From Bank` → `To Credit Card`, lowering both the paying bank balance and the target card's pending due in one entry (excluded from operating expenses).
- **`Opening Balance`:** Supports `Bank Account`, `Cash / Wallet`, `Mutual Funds`, `Stocks`, `FD / Debt / PF`, and `Credit Card / Bill Due` (recorded as a starting liability, separate from bank cash and cash runway).
- **`Self Transfer`, `Investment` & `Investment Redemption`:** Moves cash between banks, tracks invested capital by asset bucket and broker, and logs cost basis + holding period (`Long-Term` / `Short-Term`) on redemptions.
- **`Reimbursable Expense` & `Reimbursement Received`:** Tracks work claims and payouts separately from personal operating spend.

### Dashboard & Analytics
- **Cascading Period Slicer:** `FY (Apr–Mar)` / `CY (Jan–Dec)` toggle → `Year` (`All Time` plus years with data) → `Period` (`Full Year`, `H1`/`H2`, `Q1–Q4`, and months in that year).
- **Balances:** 6-month income vs. spend bar chart, cash-only `Bank Balances`, `Credit Cards (Bills Due)` (`Open`, `Charged`, `Paid`, `Due`, `Total` row for 2+ cards, charged split, and `Net Liquid`), and `Investments` with broker sub-breakdowns.
- **Tax Helper:** Stays anchored to the Indian Financial Year even when browsing in `CY` mode. Estimates realized P&L across equity STCG (20%), equity LTCG (12.5% above ₹1.25L), FD/debt at your selected slab, 4% cess, and carry-forward loss notes *(illustrative estimate; verify against broker Tax P&L before filing)*.
- **Spending Insights:** `Official Reimbursements`, `Needs vs. Wants` with cash runway, `Curb & Invest Suggestions` (illustrative 11.5% p.a. SIP projection), `Spend Leaks` (small-ticket `≤ ₹500` and Fri–Sun weekend), `GAR Report`, `MoM` category and vendor comparisons, `Subscriptions`, `Payment Mode`, and `Top 5 Spends`.
- **Quiet Giving Handling:** Giving categories (`tithe`, `tithing`, `offering`, `charity`, `donation`, `giving`, `zakat`, `daan`) remain loggable, searchable, and CSV-exportable, but are excluded from `Needs vs. Wants`, `Curb & Invest`, `Spend Leaks`, and red/amber alert styling.

### Import, Edit & Export
- **GPay PDF & CSV Import:** Parsed locally in the browser (`pdf.js` for PDFs) with checkbox staging and `±2` day duplicate checks.
- **Edit, Delete & Search:** Tap any row in `Recent Entries` to edit or delete; search across date, notes, bank, card, broker, category, and type.
- **CSV Export:** Exports decrypted entries locally for either a custom date range or all time.

---

## Setup & Hosting

1. **Backend:** Deploy `Code.gs` as a Google Apps Script web app bound to your Google Sheet, with your API token configured in Script Properties.
2. **Frontend config:** Set `API_URL` near the bottom of the `<script>` tag in `index.html` (replacing `PASTE_YOUR_APPS_SCRIPT_EXEC_URL_HERE`) with your Apps Script `/exec` URL.
3. **GitHub Pages (Primary Host):**
   - Ensure the repository is **Public** (for free-tier GitHub Pages).
   - Go to **Settings → Pages → Source: Deploy from a branch → `main` / `(root)` → Save**.
   - Open the published GitHub Pages URL and use **Add to Home Screen** on mobile for quick access.
4. **Netlify (Optional Fallback):**
   - Points to the same GitHub repository and Google Sheet.
   - To avoid exhausting the Free plan's 300 monthly credits (15 credits per production deploy) during frequent edits, switch **Build status** to **Stop builds** under **Project configuration → Developer settings → Continuous deployment → Build settings → Configure**.
   - When ready to sync Netlify later, reactivate builds and run a single **Trigger deploy** to pull only the latest commit.
5. **Switching Hosts:** Because `localStorage` is isolated per web address, opening an alternate host link asks once for your **API Token** (and resets your `Tax Slab` / `FY–CY` defaults). All transaction data loads directly from Google Sheets.

---

## Limitations & Notes

- Credit card tracking covers principal bill balances only—not interest, late fees, billing-cycle due dates, or reward points. Your issuer statement remains the reference for due dates and minimum payments.
- Pre-card-tracking `Credit Card` expenses without a saved card name continue deducting from their original bank until edited to attach a card.
- GPay PDF parsing relies on the statement text layout matching expected labels (`Paid to` / `Sent to` / `Received from` / `Refund from`); always review staged rows before importing.
