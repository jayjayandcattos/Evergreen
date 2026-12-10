<div align="center">

# 🌿 Evergreen

**Online Banking System**

A multi-module banking platform built in PHP — core banking operations, accounting & finance, HRIS, and loan management — developed as a final project for **SBIT3C** in partial fulfillment of the requirements for **SIA101**.

[![PHP](https://img.shields.io/badge/PHP-8.x-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://www.php.net/)
[![MySQL](https://img.shields.io/badge/MySQL-MariaDB-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-5-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)](https://getbootstrap.com/)
[![jQuery](https://img.shields.io/badge/jQuery-3.7.1-0769AD?style=for-the-badge&logo=jquery&logoColor=white)](https://jquery.com/)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue?style=for-the-badge)](LICENSE)

</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Modules](#-modules)
- [Tech Stack](#-tech-stack)
- [Getting Started](#-getting-started)
- [Default Accounts](#-default-accounts)
- [Project Structure](#-project-structure)
- [Security Notes](#-security-notes)
- [Data & Privacy](#-data--privacy)
- [Known Limitations](#-known-limitations)
- [License](#-license)
- [Team](#-team)

---

## 🌟 Overview

Evergreen simulates the operations of a retail bank end to end: a customer can register, verify their email, apply for an account, transact, apply for a loan, and receive generated loan documents — while staff manage customers, employees, ledgers, payroll, and loan approvals from separate administrative interfaces.

The system is deliberately split into **four independently runnable modules** that share a single MySQL database (`BankingDB`). Each module has its own entry point, configuration file, and login flow.

---

## 🧩 Modules

| Module | Path | Purpose |
| :--- | :--- | :--- |
| **Accounting & Finance** | `accounting-and-finance/` | Chart of accounts, journal entries, trial balance, financial statements, payroll integration |
| **Bank System — Basic Operation** | `bank-system/Basic-operation/` | Customer onboarding, account applications, deposits/withdrawals, transfers, employee operations, PDF statement generation |
| **Bank System — Marketing** | `bank-system/evergreen-marketing/` | Public marketing site, customer sign-up, email verification, password reset, card & rewards pages |
| **HRIS** | `hris-sia/` | Employee records, departments, positions, attendance, payroll and payslip generation |
| **Loan Subsystem** | `LoanSubsystem/` | Loan application intake, document upload, approval workflow, amortization and generated loan PDFs |

Each module is served from its own base URL:

```
http://localhost/Evergreen/accounting-and-finance/
http://localhost/Evergreen/bank-system/Basic-operation/
http://localhost/Evergreen/bank-system/evergreen-marketing/
http://localhost/Evergreen/hris-sia/
http://localhost/Evergreen/LoanSubsystem/
```

---

## 💻 Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Backend** | PHP 8.x (mixed procedural and OOP), PDO and `mysqli` |
| **Database** | MySQL 5.7+ / MariaDB 10.4+ |
| **Frontend** | HTML5, CSS3, Bootstrap, jQuery 3.7.1, vanilla JS |
| **PDF generation** | TCPDF (via Composer), FPDF |
| **Mail** | PHPMailer 7 over Gmail SMTP |
| **Web server** | Apache — XAMPP / WAMP / LAMP |

---

## ⚙️ Getting Started

### Prerequisites

- Apache + PHP 8.x (XAMPP recommended)
- MySQL 5.7+ or MariaDB 10.4+
- Composer and Node.js, only if you want to reinstall dependencies

### 1. Clone into your web root

```bash
cd C:\xampp\htdocs
git clone https://github.com/jayjayandcattos/Evergreen.git
```

The project expects to live in a folder named `Evergreen` because internal paths are written against `/Evergreen/` as the base URL.

### 2. Create the database

```sql
CREATE DATABASE BankingDB CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

Import the schema dumps. The SQL lives per module, and several files are superseded revisions — import in this order:

| Purpose | File |
| :--- | :--- |
| Core banking schema | `bank-system/Basic-operation/database/sql/unified-sql-basic-ops-latest/unified_schemalatestnow.sql` |
| Core banking sample data | `bank-system/Basic-operation/database/sql/unified-sql-basic-ops-latest/Sampled_data.sql` |
| Accounting & finance | `accounting-and-finance/database/sql/unified_schema.sql` |
| HRIS | `hris-sia/config/unified_schema.sql` |
| Loans | `LoanSubsystem/db/loan_system.sql` |

```bash
mysql -u root -p BankingDB < bank-system/Basic-operation/database/sql/unified-sql-basic-ops-latest/unified_schemalatestnow.sql
```

### 3. Configure the database connection

There are four independent config files, one per module. All default to XAMPP's `root` with an empty password:

```
accounting-and-finance/config/database.php
bank-system/Basic-operation/config/database.php
hris-sia/config/database.php
LoanSubsystem/config/database.php
```

Update `DB_HOST`, `DB_USER`, `DB_PASS` and `DB_NAME` in each.

### 4. Configure outgoing mail

Password reset, sign-up verification and loan notifications send mail through Gmail SMTP. **No credentials are stored in the repository.** Provide them through environment variables before starting Apache:

```bash
set EVERGREEN_SMTP_USER=your-address@gmail.com
set EVERGREEN_SMTP_PASSWORD=your-16-char-app-password
```

Use a Gmail [App Password](https://myaccount.google.com/apppasswords), not your account password. If the variables are unset, mail features fail gracefully and the rest of the application keeps working.

### 5. Install dependencies (optional)

```bash
# TCPDF for statement/loan PDFs
cd bank-system/Basic-operation/operations && composer install

# HRIS frontend tooling
cd hris-sia && npm install
```

### 6. Run

Start Apache and MySQL, then open:

```
http://localhost/Evergreen/
```

---

## 🔑 Default Accounts

The sample data seeds the following administrative logins:

| Module | Username | Password |
| :--- | :--- | :--- |
| HRIS | `admin` | `password` |
| Accounting & Finance | `finance.admin` | `Finance2025` |

Seeded customer accounts (`*@evergreen.com`), employee records and teller accounts are also present in the sample data.

> ⚠️ **These are demo credentials baked into seed SQL.** They are fine for local evaluation and must be changed or removed before the system is exposed to a network.

---

## 📁 Project Structure

```text
Evergreen/
├── accounting-and-finance/          # Accounting & finance module
│   ├── config/database.php          # DB connection
│   └── database/sql/                # Schema + sanitized sample data
├── bank-system/
│   ├── Basic-operation/             # Customer portal, operations, APIs
│   │   ├── api/
│   │   ├── config/database.php
│   │   ├── operations/              # MVC app (Composer: TCPDF)
│   │   └── database/sql/            # Schema + sanitized sample data
│   ├── evergreen-marketing/         # Public site, auth, cards, rewards
│   └── archive/                     # Earlier prototype, kept for reference
├── hris-sia/                        # HRIS module (npm for Tailwind)
├── LoanSubsystem/                   # Loan applications & document generation
│   ├── config/database.php
│   ├── db/loan_system.sql
│   └── uploads/                     # Runtime uploads (empty; gitignored)
├── ngrok.yml                        # Tunnel template — add your own token locally
├── NGROK_SETUP.md
├── LICENSE
└── README.md
```

---

## 🔒 Security Notes

This is a **coursework project**, not an audited banking product. Before using it anywhere real:

- **Change every seeded password.** `admin` / `password` and `finance.admin` / `Finance2025` are in the sample data.
- **Never commit mail credentials.** They are read from `EVERGREEN_SMTP_USER` / `EVERGREEN_SMTP_PASSWORD`. Do not paste them back into the source.
- **Turn off verbose errors.** `bank-system/Basic-operation/config/database.php` sets `display_errors` to `1`; set it to `0` in any shared environment.
- **Keep `ngrok.yml` empty.** It ships as a template with no token. If you add an authtoken for a demo, use `ngrok.local.yml` (gitignored) or an environment variable.
- **Uploads are user data.** `LoanSubsystem/uploads/` receives applicant documents and ID scans. It is gitignored — keep it that way, and never commit a populated uploads folder.
- The codebase predates a security review: there is no CSRF token framework, session hardening is minimal, and several endpoints trust client-supplied identifiers. Treat it as a learning artefact.

---

## 🔐 Data & Privacy

The repository is safe to browse publicly. All personal records in the SQL dumps are **fictional**:

- Customer names, addresses, mobile numbers, birthdays and emails have been replaced with demo values (`client.one@example.com`, `123 Sample Street`, `09170000001`, …).
- Real uploaded documents — including scans of government IDs — were removed along with the `LoanSubsystem/uploads/` folder. It is now gitignored and recreated at runtime.
- Hardcoded Gmail SMTP accounts and app passwords were removed from all source files and replaced with environment lookups.

If you maintain your own fork: sanitizing the working tree does **not** rewrite existing commit history, and this repository's earlier commits contained both sample personal data and live mail credentials. Rotate any credential that was ever committed.

---

## ⚠️ Known Limitations

- The four modules duplicate authentication logic and connection helpers rather than sharing a library.
- `bank-system/archive/` is a dead prototype, kept only for reference.
- The `database/sql/` folders contain many overlapping revisions of the same schema; only the files listed in [Getting Started](#-getting-started) are current.
- No automated tests. No CI.

---

## 📜 License

Distributed under the **Apache License 2.0**. See [`LICENSE`](LICENSE) for the full text.

```
Copyright 2025 Justin Christopher Rivera and the Evergreen development team

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0
```

You may use, modify and redistribute this project, including commercially, provided you retain the copyright notice, include a copy of the license, and state any changes you made. The license includes an explicit patent grant and comes with no warranty.

---

## 👥 Team

Developed collaboratively by **SBIT3C** for SIA101.

@jayjayandcattos · @Leap0920 · @Arimetsu · @mrkadriann · @ronAa21 · @Johsua1
