# 🏦 Bank Reconciliation Tool

A free, browser-based tool that matches a **bank statement** against your **books / ledger**, lists what is missing on each side and prepares a **Bank Reconciliation Statement (BRS)**.

**▶ Live demo:** https://veera-gogasani.github.io/bank-reconciliation-tool/

🔒 **Private by design** — files are read and matched entirely inside your browser. Nothing is uploaded to any server.

---

## Why I built it

Bank reconciliation is one of the most repeated month-end tasks in accounting. Across India and USA entities I have reconciled statements from many banks against Zoho Books, QuickBooks and Tally. This tool automates the first pass — matching the obvious entries — so the time goes into investigating the real differences.

## Features

- 📂 Upload any **CSV** bank statement and ledger export (Zoho Books, QuickBooks, Tally, net banking)
- 🧭 **Auto-detects columns** (date, narration, reference, withdrawal/deposit or a single amount column) — you can change any of them
- 🔗 **One-to-one matching** on amount, within a date tolerance you choose (default ±3 days), preferring the closest date and matching references
- 📊 **Summary**: matched pairs, items only in bank, items only in books, match rate
- 🧾 **BRS** in the standard format — uncleared cheques issued, deposits not yet credited, bank credits and debits not in books — and a **difference check** against the closing balances
- ⬇ **Download** the full report as CSV for working papers
- 📱 Works on desktop and mobile, no installation

## How to use

1. Open the [live demo](https://veera-gogasani.github.io/bank-reconciliation-tool/) (or download `index.html` and open it in any browser).
2. Upload your bank statement CSV and your books CSV — or click **Load sample** on both to try it.
3. Check the column choices, set the date format and tolerances.
4. Optionally enter both closing balances to verify the BRS ties out.
5. Click **Reconcile**, review the unmatched items and download the report.

## Sample data

`samples/bank-statement.csv` and `samples/books-ledger.csv` contain a small April 2026 example with an uncleared cheque, a deposit in transit, bank charges, interest and an auto-debit. It reconciles to a difference of **0.00**.

## Tech

Single HTML file — plain HTML, CSS and JavaScript, no frameworks, no dependencies, no tracking.

## Disclaimer

For working use only. Always review matches and unmatched items before posting adjustment entries.

---

Built by **[Veeranjaneyulu Gogasani](https://github.com/Veera-Gogasani)** · Finance & Accounting Manager
