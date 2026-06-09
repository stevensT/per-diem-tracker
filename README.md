# Per Diem Tracker

A single-file, mobile-first web app for logging per diem expenses on work trips and exporting a clean, formatted Excel (`.xlsx`) report for reimbursement.

Everything lives in one file — [`per-diem-tracker.html`](per-diem-tracker.html). No build step, no server, no dependencies, no internet required.

## Features

- **Fast field logging** — date defaults to today, big tap-target category buttons (Meals / Transport / Lodging / Misc), numeric keypad for amounts, optional description. After each entry the date and category stick so repeat logging is just type-amount-tap.
- **Configurable daily per diem** — set one daily limit per trip.
- **Live over/under** — each day shows spent vs. limit with a green *Under* / red *Over* badge, plus a running trip total.
- **Saves on device** — entries persist in the browser (`localStorage`), so you can close the tab and come back mid-trip.
- **Formatted Excel export** — one tap produces a `.xlsx` with two sheets:
  - **Summary** — trip totals plus a per-day breakdown with color-coded over/under.
  - **Itemized** — every line item (date, category, description, amount).

  The workbook is generated entirely in-browser by a small, dependency-free OOXML writer, so export works offline.

## Usage

Open `per-diem-tracker.html` in any modern browser.

### On iPhone
iOS browsers can't open local HTML files directly. Use the free **Documents by Readdle** app: copy the file into it and tap to open — its built-in browser runs the app fully (JavaScript + saving). Always reopen it from the same app, since saved data is tied to that browser engine.

## Tech notes

- Pure HTML/CSS/JS in one file.
- `localStorage` key: `perdiem_tracker_v1`.
- The `.xlsx` writer hand-rolls a stored (uncompressed) ZIP + OOXML parts + `styles.xml` (currency number formats, colored fills, borders). Output validated with openpyxl.

## License

MIT
