**Family Budget Tracker Website with SQL**

**Lecture time**
Tuesday 17:00–20:00

**Group number and name**
26B033033 Nurgali Yersultan
26B033032 Zhamalidenov Zhenisbek 

**Team number**
TODO: add team number

**Project name**
Family Budget Tracker Website with SQL (Full PWA & Receipt OCR Edition)

### Team

| Student ID | GitHub username | Contribution |
| --- | --- | --- |
| 26B033032 | Zhamalidenov Zhenisbek  | Backend (`app.py`), SQLite schema & migrations (`database.sql`), receipt OCR (`receipt_ocr.py`), CSV/JSON financial reports, Telegram 2FA, audit logging, PWA (`manifest.webmanifest`, `sw.js`, `offline.html`), Docker (`Dockerfile`), tests (`tests/`) |
| 26B033033 | Nurgali Yersultan | Frontend templates & UI (`templates/`, `static/style.css`, `static/app.js`), layout & styling |
Family & chat features (`templates/family.html`, `templates/chat.html`), testing & documentation (`README.md`)

 |

### What the system does

Family Budget Tracker is a Progressive Web App (PWA) for households to manage shared finances, budgets, and savings in one place.

* **Family roles (`Admin`, `Parent`, `Child`):** Members register and log in with role-based access control and optional Telegram-based two-factor authentication (2FA).
* **Expenses, incomes, budgets & savings goals:** Users record expenses and incomes, set category spending limits (`templates/budget.html`), and track shared savings goals.
* **Receipt OCR scanning:** Users upload receipt photos (`templates/scan.html`), and `receipt_ocr.py` extracts merchant, date, amount, and category, checks for duplicate expenses on the same date and amount, and falls back to manual entry if Tesseract OCR is unavailable.
* **Financial reports (CSV & JSON):** Users import CSV/JSON reports (`templates/reports.html`), analyze budget limit utilization, edit rows inline, and export reports in CSV and JSON formats.
* **Family communication & gamification:** Includes a household chat (`templates/chat.html`), family management (`templates/family.html`), and gamification tracking.
* **Admin panel & audit logs:** Admins manage users and roles (`templates/admin_users.html`), review uploaded reports, and monitor system activity stored in `audit_logs`.
* **PWA & offline support:** Installable web app (`static/manifest.webmanifest`, `static/icons/`) with service worker caching (`static/sw.js`) and an offline fallback page (`templates/offline.html`).
* **Data storage:** Stored in a local relational SQLite database (`budget.db`, initialized from `database.sql`) with 8 core tables (`users`, `expenses`, `incomes`, `budgets`, `savings_goals`, `messages`, `uploaded_reports`, `audit_logs`).



### How to run

You need Python 3.10+ (tested on Python 3.14) and Git. Tesseract OCR is optional (manual receipt entry works without it).

1. Get the code:
```bash
git clone https://github.com/ers070607ii-dotcom/project.git
cd project

```


2. Create a virtual environment and install dependencies:
```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

```


3. Start the site:
```bash
python3 app.py

```


`app.py` initializes the SQLite database (`budget.db`), seeds initial activity logs, and starts the Flask server on `[http://127.0.0.1:5000](http://127.0.0.1:5000)`.
4. (Optional) Run with Docker:
```bash
docker build -t family-budget-tracker .
docker run -p 5000:5000 family-budget-tracker

```


5. Log in with a demo account (create or use seeded demo credentials):

| Role | Email / Username | Password |
| --- | --- | --- |
| Admin | `demo@family.com` *(TODO: confirm seeded demo email)* | `2007.Ersultan` |

6. Run the tests:
```bash
pytest -q

```


*(Runs `tests/test_app_flow.py` and `tests/test_receipt_parser.py` against `tests/sample_receipt.jpg`.)*



### Status of the demo components

| Component | Status | Where |
| --- | --- | --- |
| 5+ functions | ✅ Done (8 main functions) | See the list below |
| Multi-language | TODO: check if implemented or mark Partly / Missing | `templates/settings.html`, `templates/base.html` |
| Search | ✅ Done (expense/report filtering & inline search) | `app.py`, `templates/expenses.html`, `templates/reports.html` |
| Admin panel | ✅ Done | `app.py`, `templates/admin_users.html`

 |

### 5+ functions

1. **Authentication, role-based access & Telegram 2FA:** `Admin`, `Parent`, and `Child` permissions, login verification, Telegram unlinking flow, and `audit_logs` tracking (`log_activity()` in `app.py`, `templates/auth.html`, `templates/settings.html`).
2. **Expenses, incomes & category budgets:** Full CRUD for household expenses, incomes, budget limit utilization, and savings goals (`app.py`, `database.sql`, `templates/expenses.html`, `templates/budget.html`).
3. **Receipt OCR scanning & duplicate guard:** Image upload, OCR text parsing for merchant/date/amount/category, `OCRUnavailable` manual fallback, and duplicate expense confirmation (`scan()` and `scan_confirm()` in `app.py`, `receipt_ocr.py`, `templates/scan.html`).
4. **CSV/JSON report import, inline editing & export:** Parses uploaded CSV/JSON files, calculates budget utilization, allows inline row editing, and exports CSV/JSON reports (`app.py`, `templates/reports.html`, `reports.html`).
5. **Family management & household chat:** Manage family members and exchange messages inside the household (`app.py`, `templates/family.html`, `templates/chat.html`).
6. **Gamification & dashboard summaries:** Financial overview charts/totals and gamification calculations (`app.py`, `templates/dashboard.html`).
7. **Admin user management & audit logs:** View and manage users, roles, uploaded reports, and system activity logs (`app.py`, `templates/admin_users.html`).
8. **PWA offline caching & Docker deployment:** Installable manifest, service worker caching, offline fallback page, and container build (`static/manifest.webmanifest`, `static/sw.js`, `templates/offline.html`, `Dockerfile`).



### Project structure

```text
app.py                         Flask application, routes, auth, 2FA, reports, audit logging, DB init
receipt_ocr.py                 Receipt image loading, OCR text extraction, field parsing & fallback
database.sql                   SQLite relational schema (8 tables)
budget.db                      Local SQLite database file
reports.html                   Standalone/exportable report view
requirements.txt               Python dependencies
Dockerfile, .dockerignore      Docker container configuration
README.md                      Project overview and setup instructions
templates/                     Jinja2 HTML templates
  base.html, auth.html         Base layout and login/registration views
  dashboard.html               Main financial summary and gamification dashboard
  expenses.html, budget.html   Expense tracking and category budget limits
  scan.html                    Receipt upload and OCR confirmation form
  reports.html                 CSV/JSON report import, utilization analysis, inline edit & export
  family.html, chat.html       Family member management and household chat
  admin_users.html             Admin user and role management panel
  settings.html, about.html    User/Telegram 2FA settings and project info
  offline.html                 PWA offline fallback page
static/                        Frontend assets and PWA files
  style.css, app.js            Styling and client-side interactivity
  manifest.webmanifest, sw.js  PWA manifest and service worker cache
  icons/, uploads/             App icons (192/512/apple-touch) and uploaded receipt images
tests/                         Automated pytest suite
  test_app_flow.py             End-to-end authentication, budget, and workflow tests
  test_receipt_parser.py       Receipt OCR parser unit tests
  sample_receipt.jpg           Sample receipt image for parser testing
```[cite: 3, 4, 11]

### Documentation & reports
| File | Contents |
| :--- | :--- |
| `README.md` | Project description, features, and local setup steps |
| `database.sql` | Relational schema for `users`, `expenses`, `incomes`, `budgets`, `savings_goals`, `messages`, `uploaded_reports`, and `audit_logs` |
| `Individual Report (2).pdf` | Individual report for Nurgali Yersultan (`26B033033`) covering backend, SQLite, OCR, reports, 2FA, PWA, and bug fixes |
| `TODO: docs/project.md & diagrams` | Aim, objectives, competitor analysis, SWOT, use-case diagram, and ER diagram for the group report[cite: 3, 6, 11] |

### Features in detail
* **Receipt OCR & Duplicate Guard:** Uploaded images in `static/uploads/` are processed by `receipt_ocr.py` to pre-fill amount, date, category, and merchant note. Before inserting into `expenses`, `scan_confirm()` checks whether an expense with the same date and amount already exists and prompts the user for confirmation. If Tesseract OCR is not installed on the machine, `OCRUnavailable` triggers a clean fallback to manual form entry.
* **CSV/JSON Reporting & Budget Utilization:** Users upload external CSV or JSON financial files into `uploaded_reports`, inspect how spending compares against category limits in `budgets`, edit entries inline in `templates/reports.html`, and download updated CSV or JSON files.
* **Telegram 2FA & Audit Logging:** Users can link or unlink Telegram for two-factor login verification in `templates/settings.html`. System actions and logins are recorded in `audit_logs` via `log_activity()`, which uses Flask's `has_request_context()` to log `"system"` during startup `init_db()` and `request.remote_addr` during active HTTP requests.
* **Progressive Web App (PWA) & Offline Support:** `static/manifest.webmanifest` and `static/icons/` allow installing the site on desktop and mobile devices, while `static/sw.js` caches core assets and serves `templates/offline.html` when the network is unavailable.
* **Security & Reliability:** Parameterized SQLite queries (`budget.db`), role checks separating `Admin`, `Parent`, and `Child` permissions, audit trails in `audit_logs`, and automated tests in `tests/test_app_flow.py` and `tests/test_receipt_parser.py`[cite: 3, 4, 5, 11].

```
