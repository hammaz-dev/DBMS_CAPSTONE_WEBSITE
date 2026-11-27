# 🚦 SmartChallan — Traffic Violation & Smart Challan Management System

> A production-quality, enterprise-grade full-stack web application for traffic enforcement, automated camera violation logging, statutory e-challan generation, online citizen dispute/settlement, and executive analytics.

Built strictly according to university **DBMS curriculum requirements**: all business logic, audit enforcement and transactional integrity reside in **MySQL 8 Stored Procedures and Triggers**. The Node.js layer is intentionally thin and secure.

**Team:** Mohd Hammaz (2501010264) · Deepesh Yadav (2501010275) · Yash Singla (2501010081)

![Node](https://img.shields.io/badge/Node.js-20%2B-339933?logo=node.js&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Evidence-47A248?logo=mongodb&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)

---

## 📑 Table of Contents

1. [Project Overview](#-project-overview)
2. [Key Features](#-key-features)
3. [Technology Stack](#-technology-stack)
4. [System Architecture](#-system-architecture)
5. [Violation Lifecycle & Challan States](#-violation-lifecycle--challan-states)
6. [Database Design](#-database-design)
7. [Business Rules](#-business-rules)
8. [Demo Login Credentials](#-demo-login-credentials-all-6-roles)
9. [Quick Start Guide](#-quick-start-guide-windows--mac--linux)
10. [Docker Deployment](#-docker-deployment)
11. [DBMS Viva Demonstration Guide](#-dbms-viva-demonstration-guide)
12. [Analytical Queries](#-analytical-queries-implemented)
13. [API Overview](#-api-overview)
14. [Security Model](#-security-model)
15. [Testing](#-testing)
16. [Repository Structure](#-repository-structure)
17. [Troubleshooting](#-troubleshooting)
18. [FAQ](#-faq)
19. [Roadmap](#-roadmap)
20. [DBMS Syllabus Mapping](#-dbms-syllabus-mapping)
21. [Credits & License](#-credits--license)

---

## 📖 Project Overview

Traffic authorities must connect **vehicles, owners, drivers, licences, violations, evidence, challans, payments, officers and appeals**. When this data lives in separate paper files or spreadsheets, fines stay unpaid, evidence is lost, the same challan can be paid twice and repeat offenders go unnoticed.

SmartChallan models the **complete violation lifecycle** in a relational database and exposes it through a secure REST API and a modern React interface, together with analytical queries for repeat offenders, unpaid fines and violation hotspots.

**Why a database-centric design?**

| Concern | How it is handled |
|---|---|
| Data integrity | Primary/foreign keys, UNIQUE, CHECK and ENUM constraints |
| Atomicity | Multi-step operations run as single ACID transactions inside stored procedures |
| Concurrency | `SELECT ... FOR UPDATE` row locks plus an optimistic `version` column |
| Auditability | Triggers write every challan status change to `challan_audit` |
| Security | Role-based access in the API and least-privilege roles in MySQL |
| Analytics | Views, CTEs and window functions; optional MongoDB aggregation pipelines |

---

## ✨ Key Features

### For citizens / vehicle owners
- Look up challans by **registration number** or **challan number**
- View a **lifecycle timeline** (Recorded → Challan → Paid / Appealed / Cancelled)
- **Simulated online payment** gateway (can succeed or fail)
- **File an appeal** within the 30-day window
- Download a **PDF receipt with QR code**

### For officers and administrators
- Record violations with vehicle search, licence-status warning and evidence upload
- One-click challan generation through `sp_generate_challan`
- Counter payments, batch **late-fee** application and collection reports
- Appeal adjudication queue with evidence gallery
- Full CRUD over owners, vehicles, drivers, licences, officers, violation types and locations
- **Audit trail** viewer for every challan status change

### For management
- Read-only executive dashboards with **8 SQL query charts**
- **Leaflet hotspot map** of violation locations
- MongoDB-based **camera / ANPR telemetry** analytics

### For the viva
- A dedicated **DBMS Lab** page that demonstrates COMMIT, ROLLBACK and a live concurrency race condition

---

## 🧰 Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React 18, Vite, TypeScript, TailwindCSS, shadcn/ui, React Router, Recharts, Leaflet |
| Backend | Node.js 20, Express, mysql2 (pooled, prepared statements only), Mongoose |
| Auth & validation | JWT in HttpOnly cookies, bcrypt, Zod |
| Documents | PDFKit, QRCode |
| API docs | OpenAPI 3.0 (Swagger UI) and a Postman collection |
| Primary database | MySQL 8.0 (tables, views, functions, procedures, triggers) |
| Evidence store | MongoDB (flexible evidence/ANPR metadata) |
| DevOps | Docker Compose, one-command setup script |

---

## 🏛️ System Architecture

```
                  ┌────────────────────────────────────────┐
                  │    Citizen & Department Frontends      │
                  │    React 18 + Vite + Tailwind + Shadcn │
                  └───────────────────┬────────────────────┘
                                      │ HTTP / REST / Cookies
                                      ▼
                  ┌────────────────────────────────────────┐
                  │     SmartChallan Express API Server    │
                  │ Node.js 20 + JWT (HttpOnly) + Multer   │
                  │ PDFKit + QRCode + Zod + OpenAPI / Docs │
                  └──────────┬──────────────────┬──────────┘
                             │                  │
               Prepared SQL  │                  │  Mongoose
             (mysql2/pool)   ▼                  ▼  Metadata
             ┌────────────────────────┐  ┌─────────────────────────┐
             │   MySQL 8.0 Database   │  │    MongoDB Surveillance │
             │  Stored Procedures,    │  │    Evidence Aggregations│
             │  Views, Functions,     │  │    & ANPR AI Telemetry  │
             │  Triggers & Audit Log  │  └─────────────────────────┘
             └────────────────────────┘
```

**Design principle:** *business rules live in the database.* The API validates input, authenticates the user, then calls a stored procedure. This guarantees the same rules apply no matter which client talks to the data.

**Request flow (payment example)**

```mermaid
sequenceDiagram
    participant UI as React UI
    participant API as Express API
    participant DB as MySQL
    UI->>API: POST payment (JWT cookie)
    API->>API: Verify role, validate with Zod
    API->>DB: CALL sp_process_payment(...)
    DB->>DB: Lock challan row, verify status and amount
    DB->>DB: INSERT payment, UPDATE challan and violation
    DB-->>API: COMMIT (or SIGNAL error and ROLLBACK)
    API-->>UI: 200 OK, or 409 / 422 with message
```

---

## 🔄 Violation Lifecycle & Challan States

```mermaid
stateDiagram-v2
    [*] --> UNPAID: challan generated
    UNPAID --> PAID: payment succeeds
    UNPAID --> APPEALED: appeal filed (within 30 days)
    APPEALED --> CANCELLED: appeal ACCEPTED
    APPEALED --> UNPAID: appeal REJECTED (+15 days)
    PAID --> [*]
    CANCELLED --> [*]
```

**Violation status:** `RECORDED → CHALLANED → PAID` or `DISPUTED → CANCELLED`.

---

## 🗄️ Database Design

### Entity-relationship overview

```mermaid
erDiagram
  OWNER ||--o{ VEHICLE : owns
  LICENSE ||--|| DRIVER : held_by
  VEHICLE ||--o{ VIOLATION : involved_in
  DRIVER |o--o{ VIOLATION : committed_by
  VIOLATION_TYPE ||--o{ VIOLATION : classifies
  LOCATION ||--o{ VIOLATION : occurs_at
  OFFICER ||--o{ VIOLATION : records
  VIOLATION ||--o{ EVIDENCE : supported_by
  VIOLATION ||--o| CHALLAN : results_in
  CHALLAN ||--o{ PAYMENT : settled_by
  CHALLAN ||--o{ APPEAL : contested_by
  OFFICER |o--o{ APPEAL : decides
  CHALLAN ||--o{ CHALLAN_AUDIT : logged_in
```

### Tables (13)

| Table | Primary key | Notable keys / constraints |
|---|---|---|
| `owner` | `owner_id` | `email` UNIQUE, phone format CHECK |
| `vehicle` | `vehicle_id` | `reg_number` UNIQUE, `owner_id` FK |
| `license` | `license_id` | `license_number` UNIQUE, `expiry_date > issue_date` |
| `driver` | `driver_id` | `license_id` FK + UNIQUE (1:1) |
| `officer` | `officer_id` | `badge_number` UNIQUE |
| `violation_type` | `type_id` | `code` UNIQUE, `base_fine > 0` |
| `location` | `location_id` | `(area, road_name, city)` UNIQUE |
| `violation` | `violation_id` | FKs to vehicle, driver (nullable), type, location, officer |
| `evidence` | `evidence_id` | `violation_id` FK, cascade delete |
| `challan` | `challan_id` | `challan_number` UNIQUE, `violation_id` UNIQUE, `version` column |
| `payment` | `payment_id` | `txn_ref` UNIQUE, `amount > 0` |
| `appeal` | `appeal_id` | CHECK: decided appeals must have officer and date |
| `challan_audit` | `audit_id` | written only by trigger |

Plus the application table **`app_user`** (username, bcrypt hash, role, optional officer/owner link) created in `09_app_user.sql`.

### Normalization

The schema is in **BCNF**: every determinant is a candidate key. Violation, penalty, payment and appeal data are separated to remove update, insertion and deletion anomalies. `challan.fine_amount` is a deliberate **historical snapshot** of the penalty at issue time, so later penalty changes never alter old challans. Balances are always **derived** (`fn_outstanding`), never stored.

### Views, functions, procedures, triggers

| Object | Type | Purpose |
|---|---|---|
| `v_outstanding_challans` | View | Unpaid challans with owner, outstanding amount, days overdue |
| `v_officer_workload` | View | Violations, challans, value issued/collected, appeals per officer |
| `v_public_challan_status` | View | Restricted citizen-safe view |
| `fn_outstanding(challan_id)` | Function | Fine + late fee − successful payments |
| `fn_late_fee(fine, due, as_of)` | Function | 10% late fee after the due date |
| `sp_generate_challan` | Procedure | Creates a challan for a RECORDED violation |
| `sp_process_payment` | Procedure | Atomic payment with row lock |
| `sp_violation_to_payment` | Procedure | **Mandatory challenge:** violation → challan → payment in one transaction |
| `sp_file_appeal` | Procedure | UNPAID challans only, 30-day window |
| `sp_decide_appeal` | Procedure | ACCEPTED cancels, REJECTED restores UNPAID + 15 days |
| `sp_apply_late_fees` | Procedure | Batch late-fee application |
| `trg_violation_bi` | Trigger | Blocks future-dated violations |
| `trg_payment_bi` | Trigger | Blocks payment on PAID/CANCELLED challans and over-payment |
| `trg_challan_bu` | Trigger | Increments the optimistic-lock `version` |
| `trg_challan_au` | Trigger | Writes every status change to `challan_audit` |

### Indexes
`(vehicle_id, violation_dt)`, `(location_id, violation_dt)`, `officer_id`, `(status, due_date)` on challan, `(challan_id, status)` on payment, `paid_at`, and `challan_id` on appeal — each tied to a specific query pattern.

---

## 📏 Business Rules

| ID | Rule | Enforced by |
|---|---|---|
| BR1 | Registration, licence, badge, challan and transaction numbers are unique | UNIQUE constraints |
| BR2 | A vehicle has exactly one registered owner | FK `vehicle.owner_id` |
| BR3 | A driver holds exactly one licence | UNIQUE FK |
| BR4 | A violation has one officer, one location, one vehicle; driver may be unknown | FKs, nullable `driver_id` |
| BR5 | A violation produces at most one challan | UNIQUE `challan.violation_id` |
| BR6 | Fine = violation-type base fine; due date = issue date + 30 days | `sp_generate_challan` |
| BR7 | Late fee = 10% of fine after due date | `fn_late_fee`, `sp_apply_late_fees` |
| BR8 | Only UNPAID challans can be paid, for the **exact** outstanding amount | `sp_process_payment`, `trg_payment_bi` |
| BR9 | Appeals only on UNPAID challans within 30 days | `sp_file_appeal` |
| BR10 | Accepted appeal cancels; rejected appeal restores UNPAID with +15 days | `sp_decide_appeal` |
| BR11 | Every challan status change is audited | `trg_challan_au` |
| BR12 | Payment and status updates are atomic; concurrent updates cannot corrupt state | Transactions, row locks, `version` |

---

## 🔑 Demo Login Credentials (All 6 Roles)

The system includes pre-seeded demo accounts with bcrypt password hashes (`password123`). You can sign in using credentials or use the **1-Click Demo Switcher** directly in the UI navbar:

| Role | Username | Password | Operational Section | Capabilities & Permissions |
|---|---|---|---|---|
| **OFFICER** | `officer_vikram` | `password123` | `/officer` | Search vehicle, record violation, upload radar evidence, trigger `sp_generate_challan`, view personal workload. *(No payment access.)* |
| **PAYMENT_ADMIN** | `payment_admin` | `password123` | `/payments` | Outstanding challan ledger, counter payment via `sp_process_payment`, batch late fees `sp_apply_late_fees`, collection reports. |
| **APPEAL_OFFICER** | `appeal_kavita` | `password123` | `/appeals` | Pending appeal queue, evidence gallery inspection, adjudicate via `sp_decide_appeal` (ACCEPTED / REJECTED). |
| **TRAFFIC_ADMIN** | `traffic_admin` | `password123` | `/admin` | Full relational CRUD on owners, vehicles, drivers, licenses, officers, violation rules, locations, app users, and audit trail ledger. |
| **MANAGEMENT** | `management_lead` | `password123` | `/analytics` | Read-only executive analytics dashboards (8 SQL query charts, Leaflet hotspot map, MongoDB AI telemetry). |
| **CITIZEN / OWNER** | `citizen_aarav` | `password123` | `/` (Citizen Portal) | Search by registration or challan number, view lifecycle timeline, simulate online payment, file appeal, download PDF receipt with QR code. |

> ⚠️ **Demo credentials only.** Change every password and the `JWT_SECRET` before any real deployment.

### Permission matrix

| Capability | Officer | Payment Admin | Appeal Officer | Traffic Admin | Management | Citizen |
|---|:--:|:--:|:--:|:--:|:--:|:--:|
| Record violation / evidence | ✅ | – | – | ✅ | – | – |
| Generate challan | ✅ | – | – | ✅ | – | – |
| Process payment | – | ✅ | – | ✅ | – | ✅ (own) |
| Apply late fees | – | ✅ | – | ✅ | – | – |
| Decide appeals | – | – | ✅ | ✅ | – | – |
| File appeal | – | – | – | – | – | ✅ (own) |
| Master-data CRUD | – | – | – | ✅ | – | – |
| View analytics | – | – | – | ✅ | ✅ | – |
| View audit log | – | – | – | ✅ | – | – |

---

## ⚡ Quick Start Guide (Windows / Mac / Linux)

### Prerequisites

| Requirement | Version | Notes |
|---|---|---|
| Node.js | v20 or higher | Verified on v26.7.0 |
| MongoDB | Running on `27017` | Used for evidence metadata |
| MySQL | 8.0 (8.0.31+ recommended), running on `3306` | 8.0.31+ needed for `EXCEPT` / `INTERSECT` |
| Git | any | optional |

### 1. Configure MySQL password in `.env`

Set your MySQL password in `backend/.env` or the root `.env`. When both files exist, values in the root `.env` take precedence; the backend file is also loaded when commands are run from the project root.

```env
PORT=5000
NODE_ENV=development
CLIENT_URL=http://localhost:5173

MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_USER=root
MYSQL_PASSWORD=<your_mysql_root_password>
MYSQL_DATABASE=traffic_challan

MONGO_URI=mongodb://127.0.0.1:27017/traffic_challan
JWT_SECRET=smart_challan_secret_jwt_key_2026_super_secure
```

If the API reports `Access denied for user`, correct `MYSQL_USER` and `MYSQL_PASSWORD` for your local MySQL account, then restart the backend before recording violations.

### 2. Run database setup & migration (one command)

Seeds the MySQL schema, views, functions, stored procedures, sample data, app users, and MongoDB evidence documents:

```bash
npm run setup
```

### 3. Run the automated integration test suite

Verifies RBAC, stored-procedure generation, duplicate payment rejection (409), wrong amount rejection (422), concurrency double-payment race lock, and transaction rollback:

```bash
npm test
```

### 4. Start the application

**Terminal 1 — Backend API**

```bash
npm run backend
# API runs on http://localhost:5000
# OpenAPI Swagger docs at http://localhost:5000/api/docs
```

**Terminal 2 — Frontend React app**

```bash
npm run frontend
# Frontend runs on http://localhost:5173
```

### 5. Quick smoke test
1. Open `http://localhost:5173` and search a registration number from the sample data (for example `UP14AB1234`).
2. Use the navbar **Demo Switcher** to sign in as `officer_vikram` and record a violation.
3. Switch to `payment_admin` and pay the generated challan.
4. Open `/analytics` as `management_lead` and confirm the dashboards update.

### Manual SQL setup (without Node scripts)

```bash
mysql -uroot -p < traffic_challan_dbms/01_schema.sql
mysql -uroot -p < traffic_challan_dbms/02_views_functions_triggers.sql
mysql -uroot -p < traffic_challan_dbms/03_procedures.sql
mysql -uroot -p < traffic_challan_dbms/04_sample_data.sql
mysql -uroot -p < traffic_challan_dbms/09_app_user.sql
mongosh traffic_challan_dbms/07_mongodb_evidence.js
```

> In **MySQL Workbench**, turn off *Safe Updates* (Edit → Preferences → SQL Editor), run files in the order above, and open a **separate connection** for each tab when demonstrating concurrency.

---

## 🐳 Docker Deployment

To run with docker-compose:

```bash
docker-compose up --build
```

This launches:

| Container | Port | Notes |
|---|---|---|
| `smartchallan_mysql` | 3306 | Auto-executes `01_schema.sql` through `09_app_user.sql` |
| `smartchallan_mongo` | 27017 | Evidence metadata store |
| `smartchallan_backend` | 5000 | Express API + Swagger docs |
| `smartchallan_frontend` | 5173 | React app |

Useful commands:

```bash
docker-compose logs -f smartchallan_backend   # follow API logs
docker-compose down                           # stop containers
docker-compose down -v                        # stop and wipe database volumes
```

---

## 🎓 DBMS Viva Demonstration Guide

Visit the **DBMS Lab** screen at `http://localhost:5173/dbms-lab` during evaluation/viva.

### Challenge 1 — Multi-step atomic transaction (Atomicity)

Demonstrates `sp_violation_to_payment`, which coordinates:

1. Record violation (`violation` table)
2. Compute base fine and issue challan (`challan` table)
3. Execute payment settlement (`payment` table)

- **COMMIT test:** when all steps succeed, all tables update together.
- **ROLLBACK test:** simulates a banking-gateway failure mid-transaction. MySQL rolls back the entire transaction — neither the challan nor the payment persists, preserving state consistency.
- **SAVEPOINT:** the procedure marks `after_challan` so a later step can be undone without losing earlier work (see `05_transactions_demo.sql`).

### Challenge 2 — Simultaneous double-payment race (Isolation)

Fires two simultaneous payment requests for the exact same challan using `Promise.allSettled`.

**Outcome:** exactly **one** request succeeds (`200 OK`) and the second is rejected (`409 Conflict`), prevented by `SELECT ... FOR UPDATE` row-level pessimistic locking and optimistic version tracking (`version = version + 1`).

```mermaid
sequenceDiagram
    participant A as Session A
    participant DB as MySQL (row lock)
    participant B as Session B
    A->>DB: SELECT ... FOR UPDATE (lock challan)
    B->>DB: CALL sp_process_payment (waits for lock)
    A->>DB: INSERT payment, UPDATE challan = PAID, COMMIT
    DB-->>B: lock released, status is PAID
    B-->>B: rejected: challan not payable (409)
```

### Suggested viva talking points
- Why are business rules in stored procedures rather than in Node.js?
- What does each ACID letter mean, and where is it visible in this project?
- Why is `fine_amount` stored on the challan if it can be derived from `violation_type`? (historical snapshot)
- How does the system stop a double payment even if two servers run at once?
- Difference between pessimistic (`FOR UPDATE`) and optimistic (`version`) locking.
- How do prepared statements stop SQL injection?

---

## 📊 Analytical Queries Implemented

All 8 queries from Section 3 are fully operational in `traffic_challan_dbms/05_advanced_queries.sql` and visualised on `/analytics`:

| # | Query | Technique |
|---|---|---|
| 1 | **Repeat Offenders:** vehicles with ≥ 2 violations in the past 6 months | JOIN, GROUP BY, HAVING |
| 2 | **High Unpaid Fine Defaulters:** outstanding fines above a configurable threshold | View + filter |
| 3 | **Violation Hotspots:** radar junctions ranked, plotted on the Leaflet map | CTE + `RANK()` |
| 4 | **Monthly Collections with Running Total:** `SUM(monthly_amount) OVER (...)` with month-over-month growth % | Window functions |
| 5 | **Appealed vs Non-Appealed Comparison:** dispute settlement ratio | Set operations / `UNION ALL` |
| 6 | **Collection Efficiency per Violation Type:** recovery rate % per infraction code | Conditional aggregation |
| 7 | **License Risk:** infractions by drivers with SUSPENDED or EXPIRED licences | JOIN + filter |
| 8 | **Officer Workload:** live invocation of `v_officer_workload` | View |

> 💡 The threshold in query 1 is configurable. The course brief asks for **more than 5 violations in six months**; set the value accordingly when demonstrating that exact requirement.

---

## 🔌 API Overview

Interactive documentation: **`http://localhost:5000/api/docs`** (OpenAPI 3.0). A Postman collection is included in `backend/src/docs/`.

| Route module | Used by | Typical operations | Backed by |
|---|---|---|---|
| Auth | everyone | login, logout, current user, demo switch | `app_user`, JWT cookie |
| Citizens | citizen | search challan, view timeline, pay, appeal, download receipt | `v_public_challan_status`, `sp_process_payment`, `sp_file_appeal` |
| Officers | officer | vehicle lookup, record violation, upload evidence, generate challan | `sp_generate_challan`, Mongoose model |
| Payments | payment admin | outstanding ledger, counter payment, late fees | `v_outstanding_challans`, `sp_process_payment`, `sp_apply_late_fees` |
| Appeals | appeal officer | pending queue, decide appeal | `sp_decide_appeal` |
| Admin | traffic admin | CRUD on master data, audit trail | base tables, `challan_audit` |
| Analytics | management | dashboard queries, hotspot map, telemetry | 8 SQL queries, MongoDB aggregations |
| Demo | viva | COMMIT / ROLLBACK demo, concurrency race | `sp_violation_to_payment` |

**Error mapping**

| Database condition | HTTP status |
|---|---|
| `SIGNAL SQLSTATE '45000'` – rule violation (e.g. wrong amount) | `409` / `422` with the procedure's message |
| Duplicate key (`1062`) | `409 Conflict` |
| Missing / invalid JWT | `401 Unauthorized` |
| Role not permitted | `403 Forbidden` |
| Validation failure (Zod) | `400 Bad Request` |

Stack traces are never returned to the client.

---

## 🔒 Security Model

- **Authentication:** JWT stored in **HttpOnly** cookies (not readable by JavaScript).
- **Authorisation:** role checks in API middleware; UI menus are hidden per role, but the server is the source of truth.
- **SQL injection:** `mysql2` **prepared statements only** — no string-concatenated SQL.
- **Input validation:** Zod schemas on every request body and query.
- **Passwords:** bcrypt hashes; plaintext never stored.
- **Database privileges:** least-privilege MySQL roles (officer, payment admin, appeal officer, management, admin). Money moves only through `sp_process_payment`; payment admins have no direct `INSERT` on `payment`.
- **Idempotency:** `txn_ref` is UNIQUE, so replayed payment requests cannot double-charge.
- **Audit:** all challan status changes recorded by trigger.

**Hardening checklist before real use:** rotate `JWT_SECRET`, change all demo passwords, enable HTTPS and `Secure` cookies, restrict CORS to the real frontend origin, add rate limiting on login, and run MySQL/MongoDB with authentication enabled.

---

## 🧪 Testing

```bash
npm test
```

| Area | What is verified |
|---|---|
| RBAC | Each role can reach only its permitted routes |
| Challan generation | `sp_generate_challan` creates a challan for a RECORDED violation |
| Duplicate payment | Second payment on a PAID challan → `409` |
| Wrong amount | Payment not equal to outstanding → `422` |
| Concurrency | Two simultaneous payments → exactly one succeeds |
| Rollback | Simulated failure leaves no challan and no payment |

SQL-level demonstrations (COMMIT, ROLLBACK, SAVEPOINT, appeals, late fees, optimistic lock) live in `05_transactions_demo.sql`; security checks in `06_security.sql`.

---

## 📁 Repository Structure

```
├── backend/
│   ├── src/
│   │   ├── config/          # MySQL pool & MongoDB Mongoose connections
│   │   ├── middleware/      # JWT RBAC, Zod validation, Centralized Error Handler
│   │   ├── models/          # MongoDB Evidence Metadata Mongoose Model
│   │   ├── routes/          # Auth, Citizens, Officers, Payments, Appeals, Admin, Analytics, Demo
│   │   ├── services/        # PDFKit receipt generator with QR Code
│   │   ├── docs/            # OpenAPI 3.0 swagger.json & Postman Collection
│   │   └── scripts/         # setupDb.js & runTests.js
│   ├── .env.example
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── components/      # Navbar, Footer, StatusBadge, PaymentModal, AppealModal, HotspotMap
│   │   ├── context/         # AuthContext (RBAC state & 1-click role switcher, Dark Mode)
│   │   ├── pages/           # Landing, Detail, Login, Officer, Payment, Appeal, Admin, Analytics, Lab
│   │   ├── types/           # TypeScript interfaces
│   │   └── main.tsx
│   ├── vite.config.ts
│   └── package.json
├── traffic_challan_dbms/
│   ├── 01_schema.sql                  # 13 relational tables
│   ├── 02_views_functions_triggers.sql# Views, fn_outstanding, fn_late_fee, audit & payment triggers
│   ├── 03_procedures.sql              # sp_generate_challan, sp_process_payment, sp_violation_to_payment...
│   ├── 04_sample_data.sql             # Test vehicles, officers, violation types, locations
│   ├── 05_advanced_queries.sql        # 8 analytical dashboard SQL queries
│   ├── 07_mongodb_evidence.js         # MongoDB schema, seed & aggregation pipelines
│   └── 09_app_user.sql                # App users table & bcrypt credentials
├── docker-compose.yml
├── README.md
└── package.json
```

### npm scripts

| Command | Action |
|---|---|
| `npm run setup` | Create schema, seed data, app users and MongoDB evidence |
| `npm test` | Run the integration test suite |
| `npm run backend` | Start the API on port 5000 |
| `npm run frontend` | Start the React app on port 5173 |

---

## 🛠️ Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `Access denied for user` | Wrong `MYSQL_USER` / `MYSQL_PASSWORD` | Correct `.env`, restart the backend |
| `ECONNREFUSED 3306` | MySQL not running | Start the MySQL service |
| `MongooseServerSelectionError` | MongoDB not running | Start MongoDB on `27017` |
| `Duplicate key name 'idx_...'` | Object scripts run twice without reloading | Re-run schema and data first, or use `npm run setup` |
| `Duplicate entry ... for key 'uq_challan_no'` | Demo script re-run on already modified data | Reset the database with `npm run setup` |
| Error 1175 in Workbench | Safe Updates enabled | Disable it in Preferences and reconnect |
| Procedure fails to create in Workbench | `DELIMITER $$` lines missing | Run the **entire** file, not a selection |
| Concurrency demo does not block | Both tabs share one session | Use separate connections or the DBMS Lab page |
| `EXCEPT`/`INTERSECT` syntax error | MySQL older than 8.0.31 | Upgrade, or use the `UNION ALL` variant |
| Port already in use | Another process on 5000 / 5173 | Change `PORT` or stop the other process |
| `TX OPEN` stuck in Workbench | Script stopped mid-transaction | Run `ROLLBACK;` or reconnect |

---

## ❓ FAQ

**Why are procedures used instead of writing the logic in Node.js?**
So the rules are enforced no matter who connects, and so the project demonstrates the DBMS syllabus (transactions, triggers, procedures) directly in SQL.

**Can a challan be paid partially?**
No. The exact outstanding amount is required (BR8). Failed payment attempts are stored with status `FAILED` and do not change the challan.

**What happens to late fees?**
`sp_apply_late_fees(as_of)` adds a 10% late fee to every UNPAID challan past its due date; `fn_outstanding` always includes it.

**Where is evidence stored?**
File references and basic metadata are in the `evidence` table; rich, variable metadata (camera, ANPR confidence, tags) is in MongoDB.

**Is the payment gateway real?**
No. It is a simulated gateway that can succeed or fail, so the rollback behaviour can be demonstrated safely.

---

## 🗺️ Roadmap

- [ ] Real payment-gateway integration with webhook callbacks
- [ ] SMS / e-mail reminders for overdue challans
- [ ] Real-time ANPR event streaming (MongoDB change streams)
- [ ] Table partitioning of `violation` by month
- [ ] Scheduled MySQL event for nightly late-fee processing
- [ ] Multi-language UI (English, Hindi)
- [ ] Mobile app for field officers with offline capture
- [ ] BigQuery export of the star-schema warehouse

---

## 🎓 DBMS Syllabus Mapping

| Syllabus area | Where it is demonstrated |
|---|---|
| ER / EER | Vehicle–owner–driver–violation model; evidence specialization handled via MongoDB |
| Keys & integrity | UNIQUE registration, licence, challan and transaction numbers; FKs; CHECKs |
| Normalization | BCNF decomposition with documented snapshot attribute |
| SQL (CO2) | Joins, correlated subqueries, set operations, views, windows, CTEs |
| Transactions (CO3) | `sp_violation_to_payment` with COMMIT, ROLLBACK, SAVEPOINT |
| Concurrency (CO3) | Row locks, `version` column, double-payment race demo |
| Security (CO3) | MySQL roles, least privilege, prepared statements, JWT RBAC |
| Analytics (CO4) | Star schema (`fact_violation` + dimensions), `WITH ROLLUP` |
| NoSQL (CO4) | MongoDB evidence documents and aggregation pipelines |

---

## 🙌 Credits & License

**Authors:** Mohd Hammaz (2501010264), Deepesh Yadav (2501010275), Yash Singla (2501010081)

Developed as **DBMS Capstone Project 2 — Traffic Violation & Smart Challan Management System**.

**License:** released for academic use. Add a `LICENSE` file (for example MIT) before publishing publicly.

> Built with ❤️ using MySQL 8, MongoDB, Node.js and React.
