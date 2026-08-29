<div align="center">

<img src="assets/kc_logo.png" alt="KC Tracker Logo" width="140"/>

# KC Tracker

**Banking Ledger & Statement Parser Suite**

</div>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.0.0-C9A84C?style=for-the-badge&logo=git&logoColor=white" alt="Version"/>
  <img src="https://img.shields.io/badge/Platform-Android_11+-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Platform"/>
  <img src="https://img.shields.io/badge/SQLCipher-Room 3-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite"/>
  <img src="https://img.shields.io/badge/AES--256-Encrypted-FF6B6B?style=for-the-badge&logo=letsencrypt&logoColor=white" alt="AES-256"/>
  <img src="https://img.shields.io/badge/license-Private-gray?style=for-the-badge" alt="License"/>
</p>

<p align="center">
  A self-hosted, multi-user financial dashboard that converts raw bank statements (PDF, CSV, Excel) into a structured, searchable ledger. Built for individuals and small businesses — featuring an auto-learning merchant intelligence engine, AES-256 encrypted bank password vault, and a fully offline encrypted backup/restore system, all behind a clean glassmorphism UI.
</p>

---

## Installation

1. Go to the [Releases](../../releases) page
2. Download [KC Tracker.apk](https://github.com/sejeeswarank/KCTracker-Andriod/releases/download/v1.0.0/KC.Tracker.apk)
3. Run the .apk file
4. Launch **KC Tracker**

---

## Supported Banks

<p align="center">
  <img src="assets/banks/hdfc.svg" alt="HDFC Bank" height="28" align="middle"/> <b>HDFC Bank</b> &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="assets/banks/bob.svg" alt="Bank of Baroda" height="28" align="middle"/> <b>Bank of Baroda</b> &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="assets/banks/iob.svg" alt="Indian Overseas Bank" height="28" align="middle"/> <b>Indian Overseas Bank</b> &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="assets/banks/indian_bank.svg" alt="Indian Bank" height="28" align="middle"/> <b>Indian Bank</b> &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="assets/banks/kvb.svg" alt="Karur Vysya Bank" height="28" align="middle"/> <b>Karur Vysya Bank</b> &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="assets/banks/canara.svg" alt="Canara Bank" height="28" align="middle"/> <b>Canara Bank</b> &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="assets/banks/sbi.svg" alt="State Bank of India" height="28" align="middle"/> <b>State Bank of India</b>
</p>

Built-in statement parsers are available for:

**HDFC · BOB · IOB · Indian Bank · KVB · Canara Bank · SBI**

Additional bank formats will be added in future releases.

---

## Features

- **Statement Parsing** — Upload PDF, CSV, or Excel bank statements and get clean, structured transactions automatically
- **Multi-Bank Support** — Built-in parsers for HDFC, IOB, Indian Bank, BOB, KVB, Canara Bank and SBI
- **Interactive Dashboard** — FullCalendar monthly view with green/red day highlights showing net daily cash flow
- **Double-Entry Ledger** — View transactions grouped by date in a debit/credit layout with inline editing
- **Merchant Intelligence** — Auto-cleans UPI/NEFT narrations and learns your custom merchant names over time
- **Analytics** — Monthly income vs expense bar charts and running balance line charts per bank
- **Statement Generator** — Export statements by preset periods (this month, last 3 months, FY, custom range)
- **Export Formats** — Download any ledger view as PDF, Excel, or plain text
- **Encrypted Vault** — Store PDF statement passwords securely — decrypted in-memory only at parse time
- **Offline Backup** — Full encrypted backup and restore with password protection; no cloud required
- **Multi-User** — Each user has an isolated database; no data is shared between accounts
- **Offline & Private** — Runs entirely on your machine; no telemetry, no internet required

---

## UI Walkthrough

### Dashboard

- Monthly calendar with colour-coded days — green for net credit, red for net debit
- Click any day to see a **Daily Summary** (total debit, credit, net balance, per-bank breakdown)
- Click **View Details** to open the full double-entry ledger for that day

### Upload

- Select your bank from the dropdown (pre-filled from your saved vault)
- Drag and drop or browse for a PDF, CSV, or Excel statement (up to 16 MB)
- Review parsed transactions before saving — a diagnostics panel warns if reconciliation fails

### Ledger View

- Side-by-side debit and credit tables for each day
- Inline edit, delete, and save custom merchant display names per transaction
- Previous / Next day navigation

### Analytics

- Monthly income vs expense bar chart
- Running balance line chart
- Per-bank balance history

### Statement Generator

- Choose from preset periods: This Month, Last Month, Last 3/6 Months, This Year, FY Current/Previous, Recent 30 Days, or a custom date range
- View the grouped ledger and export as PDF, Excel, or plain text

### Bank Password Vault

- Save encrypted PDF statement passwords per bank
- Passwords are stored with AES-256 encryption and decrypted only at parse time
- Never included in logs or exports

### Settings & Backup

- **Export Backup** — generates a password-protected `.kctbackup` file containing all your transactions, merchant aliases, and profile image
- **Import Backup** — upload a `.kctbackup` file, preview its contents, then choose **Full Restore** (overwrite) or **Merge** (add new records without touching existing ones)

---

## Security

<p>
  <img src="https://img.shields.io/badge/bcrypt-Password_Hashing-4A90D9?style=flat-square&logo=keycdn&logoColor=white" alt="bcrypt"/>
  <img src="https://img.shields.io/badge/Fernet-AES--256--CBC-FF6B6B?style=flat-square&logo=letsencrypt&logoColor=white" alt="Fernet AES-256"/>
  <img src="https://img.shields.io/badge/PBKDF2-600K_Iterations-6C63FF?style=flat-square&logo=gnuprivacyguard&logoColor=white" alt="PBKDF2"/>
  <img src="https://img.shields.io/badge/Rate_Limited-10_req%2Fmin-orange?style=flat-square&logo=cloudflare&logoColor=white" alt="Rate Limited"/>
</p>

| Concern            | Implementation                                                              |
| ------------------ | --------------------------------------------------------------------------- |
| User passwords     | bcrypt salted hash — never stored in plain text                             |
| Bank PDF passwords | AES-256 encrypted at rest; decrypted in-memory only during parsing          |
| Session integrity  | Server-side signing key; SameSite cookie policy                             |
| Login brute-force  | Rate-limited to 10 requests/min and 50 requests/hr                          |
| Backup encryption  | PBKDF2-HMAC-SHA256 (600,000 iterations) + AES-256 on all `.kctbackup` files |
| Data isolation     | Each user has a dedicated database; no cross-user data access               |

---

## Export Formats

| Format            | Scope                    |
| ----------------- | ------------------------ |
| PDF               | Single day or date range |
| Excel (.xlsx)     | Single day or date range |
| Plain Text (.txt) | Single day or date range |

Exports are generated on demand, streamed to the browser, and immediately deleted from disk.

---

## Backup Format

KC Tracker uses a custom `.kctbackup` format for offline backup and restore.

- The file header is readable without a password and shows transaction count, date range, and bank list
- The payload is fully encrypted — only decryptable with the backup password you set at export time
- **Full Restore** — overwrites the target account's data completely
- **Merge** — adds new transactions and aliases without touching existing records

---

## Requirements

- Android 11+
- 30~35MB disk space

<div align="center">

## Special Thanks

Made with ♥ for personal finance clarity

</div>
