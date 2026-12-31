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
- **`Expense` & `Income`:** Separate, type-specific category lists (`Expense` includes `Food & Dining`, `Commute & Fuel`, `Groceries`, `Bills & Utilities`, `Subscriptions`, `Family & Kids`, `Shopping`, `Tithe / Giving`, `Other`; `Income` includes `Salary / Bonus`,
