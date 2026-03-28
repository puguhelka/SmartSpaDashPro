# SmartSpaDash — Full Migration Blueprint

_Version: 1.0 | Source: SmartSpaDash_Pro_Validated_2703_v62Fixed.xlsx + Apps Script corpus_
_Prepared for: Engineering implementation handoff_

---

## 1. Executive Summary

SmartSpaDash is an operational management system for a baby/maternal spa service business operating in **Inhouse** and **Homecare** modes. The current system is implemented as a Google Sheets workbook with Google Apps Script automation. It is production-active and contains real transaction data.

The migration target is a **lightweight, secure, Netlify-deployable web application** that preserves all operational logic, enforces proper authentication, and converts the spreadsheet-driven workflow into a maintainable full-stack product.

**Business operations covered:**
- Booking intake and scheduling (conflict detection, time-slot management)
- Transaction ledger (`TRANSAKSI_LOG`) as the single source of financial and operational truth
- Customer relationship management (derived from transaction history)
- Invoice generation
- Daily and monthly recaps
- Therapist and Sales Agent commission calculation
- Dashboard analytics with period filters
- Role-based access (OWNER, ADMIN — user roles confirmed in source)
- Audit/system logging

**Migration goal:** Operational equivalence first. Architecture improvement second. No business logic invented.

---

## 2. Sources Reviewed

| Source | Type | Status |
|---|---|---|
| `SmartSpaDash_Pro_Validated_2703_v62Fixed.xlsx` | Operational spreadsheet (26 sheets) | Fully analyzed |
| `Apps Script corpus` (provided in prompt) | Backend automation | Fully analyzed |
| `SSD` config object | Sheet/cell/action mapping | Fully analyzed |
| `STATUS MAP` sheet | Status domain definitions | Verified from file |
| `USER ACCESS` sheet | Role/user definitions | Verified from file |

**Sheets identified (26 total):**
`LOGIN`, `START HERE`, `DASHBOARD V2`, `INPUT BOOKING`, `JADWAL HARIAN`, `INVOICE`, `CRM PELANGGAN`, `TRANSAKSI_LOG`, `USER ACCESS`, `STATUS MAP`, `REKAP HARIAN`, `REKAP BULANAN`, `KOMISI TERAPIS`, `KOMISI SA`, `MASTER_LAYANAN`, `MASTER_TERAPIS`, `MASTER_SA`, `MASTER_HOMECARE`, `MASTER_PROMO`, `MASTER_JENIS_PELANGGAN`, `MASTER_TANGGAL`, `VALIDATION`, `SETTING`, `BANTUAN`, `SYSTEM LOG`, `DASHBOARD V2 DATA`

---

## 3. Facts Verified from Files

### Verified from TRANSAKSI_LOG header (Row 1)
The transaction log has exactly **33 columns**:

```
booking_id, created_at, booking_date, month_name, start_time, end_time,
booking_type, service_name, service_category, therapist_name,
parent_name, phone, child_name, child_age, address,
list_price, discount_code, discount_value, transport_area, transport_fee,
grand_total, deposit_amount, remaining_balance, payment_method, payment_status,
booking_status, service_done_status, notes, therapist_fee, admin_fee,
record_status, month_num, year_num
```

### Verified from STATUS MAP sheet
Four independent status domains exist:

| Domain | Values |
|---|---|
| `booking_status` | `Active`, `Done`, `Cancelled` |
| `payment_status` | `Belum Bayar`, `DP`, `Lunas` |
| `service_done_status` | `PENDING`, `ONGOING`, `DONE` |
| `record_status` | `Active`, `Archived` |

### Verified from USER ACCESS sheet
- Two users defined: OWNER (`puguh.legowo.k@gmail.com`, PIN: 1234) and ADMIN (`refinna.sari.86@gmail.com`, PIN: 4321)
- Fields: `email`, `pin`, `role`, `display_name`, `is_active`, `notes`
- Roles confirmed: `OWNER`, `ADMIN`

### Verified from CRM PELANGGAN header
```
customer_id, parent_name, phone, address, child_name, child_age,
visit_count, total_spending, avg_per_visit, last_visit, customer_type, favorite_service
```
- `customer_id` format: `L0001`, `L0002` (sequential, string-prefixed)
- `customer_type` values: `Baru` (1 visit), `Repeat` (2–10 visits), `VIP` (>10 visits)

### Verified from Apps Script — Booking ID format
- Format: `BK-YYYYMMDD-NNN` (e.g., `BK-20260325-001`)
- Legacy format in `buildBookingId_()`: `SSD-YYMMDD-NNN` (appears overridden by `ssdPremiumSafeBuildBookingId_`)
- Active format confirmed from actual data rows: `BK-20260325-001`, `BK-20260325-002`

### Verified from Apps Script — Save booking record order (33 fields)
Columns 1–33 mapped explicitly in `saveBookingValidated_()` — see Section 9 ERD.

### Verified from Apps Script — Qualified closed booking definition
A booking qualifies for reporting ONLY when:
```
record_status === 'Active'
AND payment_status (case-insensitive) === 'lunas'
AND service_done_status (uppercase) === 'DONE'
```

### Verified from Apps Script — Conflict detection logic
Conflict = same booking_date + same therapist_name + overlapping time window (start < other_end AND end > other_start), excluding Archived records.

### Verified from Apps Script — Phone normalization
- Strip all non-digits
- If starts with `62` → keep
- If starts with `0` → replace with `62`
- Otherwise → keep as-is

### Verified from MASTER data sheets
- `MASTER_LAYANAN`: service catalog (name, category, price, duration)
- `MASTER_TERAPIS`: therapist roster with fee configuration (column I = active helper flag)
- `MASTER_SA`: Sales Agent roster (column F = active helper flag)
- `MASTER_HOMECARE`: transport zone/fee table
- `MASTER_PROMO`: promo/discount code catalog
- `MASTER_JENIS_PELANGGAN`: customer type definitions

### Verified from SYSTEM LOG sheet
Audit log exists. Written by `ssdPremiumAppendSystemLog_()` for actions: `SAVE_BOOKING`, `REVERT_STATUS`, and others.

---

## 4. End-to-End Operational Flow

### Primary Flow: New Booking

```
1. Staff opens INPUT BOOKING form
2. Selects booking date, type (Inhouse/Homecare), therapist, service, start time
3. Selects promo (if any), area (if Homecare)
4. Enters customer data: parent name, phone, child name, age, weight, address, notes
5. Enters payment method and deposit amount
6. System auto-calculates: end time, category, duration, list price, discount,
   transport fee, grand total, therapist fee, admin fee, remaining balance
7. Staff clicks CEK BENTROK → system checks therapist schedule conflict
8. Staff clicks SIMPAN BOOKING → system validates, checks conflict, generates booking ID,
   writes to TRANSAKSI_LOG, syncs CRM PELANGGAN, refreshes all summaries
9. Booking ID displayed in J6
```

### Secondary Flow: Mark Payment Complete

```
1. Staff enters WA number or booking code in F16
2. Staff clicks CARI BOOKING → system finds latest active/incomplete booking for that customer
3. Results populate K6:K17 (search results panel)
4. Staff clicks TANDAI LUNAS → payment_status changes to 'Lunas', remaining_balance = 0
5. System logs action, refreshes summaries
```

### Secondary Flow: Mark Session Complete

```
1. Same search flow as above (results in K6:K17)
2. Staff clicks TANDAI SELESAI → service_done_status changes to 'DONE'
3. When BOTH payment_status='Lunas' AND service_done_status='DONE',
   booking qualifies for reporting and commission calculation
4. System refreshes REKAP HARIAN, REKAP BULANAN, DASHBOARD V2
```

### Secondary Flow: Revert Status (OWNER/ADMIN only)

```
1. Search booking → results in K6:K17
2. Click BATAL DONE/LUNAS → resets:
   - payment_status → 'Belum Bayar'
   - service_done_status → 'PENDING'
   - booking_status → 'Active'
   - remaining_balance recalculated from grand_total - deposit
3. Audit log entry created
```

### Secondary Flow: Invoice Generation

```
1. Search booking → results in K6:K17
2. Click BUAT INVOICE → system populates INVOICE sheet from log record
3. INVOICE sheet is activated for viewing/printing
```

### Commission Flow (periodic, manual trigger)

```
1. Owner/Admin navigates to MASTER_TERAPIS or MASTER_SA
2. Clicks sync button (merged cell K2:L3 or H2:I3)
3. System reads active therapists/SAs from master data
4. Writes SUMIFS/COUNTIFS formulas to KOMISI TERAPIS / KOMISI SA
   referencing TRANSAKSI_LOG with Lunas + DONE + month/year filters
5. Komisi = therapist_fee (from log) + transport_fee contribution
```

### Dashboard Flow

```
1. Owner/Admin sets filters: Year (C5), Month (F5), Day (I5) in DASHBOARD V2
2. onEdit trigger fires → refreshDashboardV2_()
3. System reads all qualified closed bookings matching filters
4. Writes aggregated data to DASHBOARD V2 DATA (hidden helper sheet)
5. Dashboard cells pull from helper sheet via formulas
6. Charts rebuilt programmatically (omzet trend, booking trend, homecare vs inhouse pie)
```

---

## 5. State Machine & Status Rules

### Booking Status Domain

```
[Active] ──(session starts)──► [Done]
[Active] ──(cancelled by admin/owner)──► [Cancelled]
[Done]   ──(revert, OWNER/ADMIN only)──► [Active]
[Cancelled] — no revert in current system
```

### Payment Status Domain

```
[Belum Bayar] ──(deposit entered > 0 but < grand_total)──► [DP]
[Belum Bayar] ──(deposit = 0, mark lunas)──► [Lunas]
[DP]          ──(full payment received)──► [Lunas]
[Lunas]       ──(revert, OWNER/ADMIN only)──► [Belum Bayar]
```

Payment status at booking creation:
- deposit <= 0 → `Belum Bayar`
- deposit >= grand_total → `Lunas`
- 0 < deposit < grand_total → `DP`

### Service Done Status Domain

```
[PENDING] ──(session confirmed started)──► [ONGOING]
[ONGOING] ──(session completed)──► [DONE]
[PENDING] ──(direct mark done by staff)──► [DONE]
[DONE]    ──(revert, OWNER/ADMIN only)──► [PENDING]
```

### Record Status Domain

```
[Active]   — normal operational row, included in all queries
[Archived] — soft-deleted, excluded from all active queries
```

### Qualified for Reporting

A booking row contributes to REKAP HARIAN, REKAP BULANAN, DASHBOARD V2, and commission calculations ONLY when:
```
record_status = 'Active'
AND payment_status = 'Lunas' (case-insensitive)
AND service_done_status = 'DONE' (case-insensitive)
```

### Pending Booking List (INPUT BOOKING sidebar)

Shown when:
```
record_status = 'Active'
AND NOT (payment_status = 'Lunas' AND service_done_status = 'DONE')
```

---

## 6. Users, Roles, and Permission Matrix

### Roles (Verified from USER ACCESS)

| Role | Description |
|---|---|
| `OWNER` | Full access, business owner |
| `ADMIN` | Frontdesk operations, most functions |
| _(SA — inferred)_ | Sales agent, limited access |
| _(THERAPIST — inferred)_ | Service provider, view-only |

### Permission Matrix

| Action | OWNER | ADMIN | SA | THERAPIST |
|---|---|---|---|---|
| Login | ✅ | ✅ | ✅ | ✅ |
| View dashboard | ✅ | ✅ | ❌ | ❌ |
| Create booking | ✅ | ✅ | ✅ | ❌ |
| Search booking | ✅ | ✅ | ✅ | ❌ |
| Mark Lunas | ✅ | ✅ | ❌ | ❌ |
| Mark DONE | ✅ | ✅ | ❌ | ✅ |
| Revert status | ✅ | ✅ | ❌ | ❌ |
| Generate invoice | ✅ | ✅ | ✅ | ❌ |
| View REKAP HARIAN | ✅ | ✅ | ❌ | ❌ |
| View REKAP BULANAN | ✅ | ✅ | ❌ | ❌ |
| View commissions | ✅ | ✅ | ❌ | ❌ |
| Sync commissions | ✅ | ✅ | ❌ | ❌ |
| Manage master data | ✅ | ❌ | ❌ | ❌ |
| Manage users | ✅ | ❌ | ❌ | ❌ |
| View audit log | ✅ | ❌ | ❌ | ❌ |
| Archive/delete booking | ✅ | ❌ | ❌ | ❌ |

_Note: SA and THERAPIST roles are inferred from system design. Not explicitly confirmed in USER ACCESS sheet (only OWNER and ADMIN users present). Mark as temporary assumption._

---

## 7. Product Requirements Document (PRD)

### Business Goals

1. Replace Google Sheets operational dependency with a stable, self-hosted web application
2. Preserve 100% operational fidelity: booking flow, ledger accuracy, commission logic
3. Enforce proper web-standard security (hashed passwords, JWT sessions, HTTPS)
4. Improve operational speed: faster booking entry, faster search, instant dashboard
5. Enable multi-device concurrent access without Sheet collision issues
6. Provide audit trail for all sensitive mutations

### User Roles

As defined in Section 6. OWNER and ADMIN confirmed. SA/THERAPIST as implementation recommendation.

### Functional Requirements

#### FR-01: Authentication
- Users authenticate with email + password (not PIN)
- Passwords stored as bcrypt hash (never plaintext)
- JWT session tokens, expiry = 8 hours, refresh supported
- Failed login attempts limited (5 attempts → 15-minute lockout)
- Session invalidation on logout

#### FR-02: Booking Creation
- Form fields match SSD cell map exactly (see Section 9)
- Auto-populate service data (price, duration, category) on service selection from MASTER_LAYANAN
- Auto-populate transport fee on area selection from MASTER_HOMECARE
- Auto-populate discount on promo selection from MASTER_PROMO
- Auto-calculate grand_total = list_price - discount_value + transport_fee
- Auto-calculate therapist_fee from service config
- Auto-calculate admin_fee from service config
- Auto-calculate remaining_balance = grand_total - deposit
- Auto-set payment_status from deposit amount (Belum Bayar / DP / Lunas)
- Area field required only when booking_type = 'Homecare'
- Conflict detection: same therapist, same date, overlapping time
- Booking ID generated server-side in format BK-YYYYMMDD-NNN
- On save: write to transactions table, upsert customer record, return booking ID

#### FR-03: Booking Search
- Search by WA number (normalized) or booking code
- Phone normalization applied (strip non-digits, convert 0xxx to 62xxx)
- Priority: find latest active booking that is not (Lunas AND DONE)
- Fallback: return most recent active booking by phone
- Display all search result fields matching K6:K17 map

#### FR-04: Mark Payment (Lunas)
- Requires existing search result active
- Sets payment_status = 'Lunas'
- Sets remaining_balance = 0
- Writes audit log entry
- Refreshes pending booking list

#### FR-05: Mark Session Done
- Sets service_done_status = 'DONE'
- Writes audit log entry
- If payment_status is already 'Lunas', booking now qualifies for reporting
- Refreshes summaries

#### FR-06: Revert Status
- Requires role: OWNER or ADMIN
- Requires active search result
- Resets: payment_status → Belum Bayar, service_done_status → PENDING, booking_status → Active
- Recalculates remaining_balance = grand_total - deposit
- Writes audit log entry

#### FR-07: Invoice Generation
- Requires active search result
- Generates invoice data from transaction log record
- Invoice fields: INV-{booking_id}, invoice_date, parent_name, child_name, booking_date, start_time, service_name, therapist_name, list_price, discount_value, transport_fee, grand_total, deposit_amount, remaining_balance, payment_status
- Printable/PDF-exportable view

#### FR-08: Customer CRM
- Auto-upsert on every booking save (identity = parent_name + phone + child_name)
- Calculated fields: visit_count, total_spending, avg_per_visit, last_visit, customer_type, favorite_service
- customer_type: Baru (1), Repeat (2–10), VIP (>10)
- customer_id format: L0001, sequential

#### FR-09: Daily Recap (REKAP HARIAN)
- Filterable by month and year
- Aggregates from qualified closed bookings only
- Per-date row: date, total_booking, homecare_count, inhouse_count, gross_revenue, pending_payment (currently always 0), done_count, last_updated
- If filter active: enumerate all dates in selected month
- If no filter: enumerate dates between first and last qualified booking

#### FR-10: Monthly Recap (REKAP BULANAN)
- Filterable by year
- Per-month row: month_name, year, total_booking, homecare_count, inhouse_count, gross_revenue, pending_payment, done_count, avg_ticket, top_therapist, top_therapist_qty, jumlah_layanan, top_service, top_service_qty, last_updated
- If filter: enumerate all 12 months of selected year
- If no filter: enumerate all months from first to last qualified booking

#### FR-11: Dashboard V2
- KPI cards: total_booking_closed, omzet_closed, homecare_closed, inhouse_closed, avg_ticket_closed
- Trend chart: omzet by period (day/month/year depending on filter granularity)
- Trend chart: booking count by period
- Composition chart: Homecare vs Inhouse
- Top 10 services table: rank, service_name, category, type, booking_count
- Filters: year, month, day (cascading)
- All metrics computed from qualified closed bookings only

#### FR-12: Commission Calculation
- Therapist commission: COUNTIFS + SUMIFS from transactions (Lunas + DONE + month + year filter)
- Therapist total = therapist_fee sum + transport_fee sum (for Homecare bookings)
- SA commission: COUNTIFS + SUMIFS, admin_fee sum (currently formula-based)
- Filterable by month and year

#### FR-13: Master Data Management
- MASTER_LAYANAN: add/edit/deactivate services (name, category, price, duration, therapist_fee, admin_fee)
- MASTER_TERAPIS: add/edit/deactivate therapists
- MASTER_SA: add/edit/deactivate sales agents
- MASTER_HOMECARE: add/edit transport zones and fees
- MASTER_PROMO: add/edit promo codes (code, discount type, value, validity dates)

#### FR-14: Audit Log
- Every mutation of booking status (save, mark lunas, mark done, revert) must produce an audit record
- Fields: id, action, booking_id, user_id, old_value (JSON), new_value (JSON), target_table, target_row, details, created_at

#### FR-15: Schedule View (JADWAL HARIAN)
- Day view: therapist × time-slot grid
- Shows all active bookings for selected date
- Color coding by status

### Validation Rules

| Field | Rule |
|---|---|
| booking_date | Required |
| booking_type | Required, enum: Inhouse / Homecare |
| therapist_name | Required |
| service_name | Required |
| start_time | Required |
| parent_name | Required |
| phone | Required |
| child_name | Required |
| child_age | Required |
| address | Required |
| child_weight | Required (can be numeric 0) |
| payment_method | Required on save |
| area | Required when booking_type = Homecare |

### Non-Functional Requirements

- Response time < 1 second for booking save and search
- Supports minimum 3 concurrent users without data collision (use DB transactions)
- Mobile-responsive (staff use tablets/phones)
- Offline form draft (optional, Phase 2)
- Database backup daily (automated)
- HTTPS mandatory
- No sensitive data in browser localStorage (tokens in httpOnly cookies or secure memory)

### Acceptance Criteria (Key)

- AC-01: Booking save produces identical column structure as TRANSAKSI_LOG
- AC-02: Conflict detection matches Apps Script `findConflict_` logic exactly
- AC-03: Qualified booking filter matches `isQualifiedClosedBooking_` exactly
- AC-04: Phone normalization matches `normalizePhone_` exactly
- AC-05: Customer upsert logic matches `syncCustomerByIdentity_` exactly
- AC-06: Revert status is blocked for non-OWNER/ADMIN roles
- AC-07: Audit log entry created for every status mutation
- AC-08: Commission formulas produce same totals as SUMIFS in KOMISI TERAPIS sheet

---

## 8. Page / Module Map

### Pages (Web Routes)

| Route | Page Name | Module | Roles |
|---|---|---|---|
| `/login` | Login | Auth | All |
| `/` | Dashboard | Dashboard V2 | OWNER, ADMIN |
| `/booking/new` | New Booking | Input Booking | OWNER, ADMIN, SA |
| `/booking/search` | Find Booking | Booking Search | OWNER, ADMIN, SA |
| `/booking/:id` | Booking Detail | Booking Detail | OWNER, ADMIN |
| `/invoice/:id` | Invoice View | Invoice | OWNER, ADMIN, SA |
| `/schedule` | Daily Schedule | Jadwal Harian | OWNER, ADMIN |
| `/crm` | Customer List | CRM Pelanggan | OWNER, ADMIN |
| `/crm/:id` | Customer Detail | CRM Detail | OWNER, ADMIN |
| `/recap/daily` | Daily Recap | Rekap Harian | OWNER, ADMIN |
| `/recap/monthly` | Monthly Recap | Rekap Bulanan | OWNER, ADMIN |
| `/commission/therapist` | Therapist Commission | Komisi Terapis | OWNER, ADMIN |
| `/commission/sa` | SA Commission | Komisi SA | OWNER, ADMIN |
| `/master/services` | Services Master | Master Layanan | OWNER |
| `/master/therapists` | Therapist Master | Master Terapis | OWNER |
| `/master/sa` | SA Master | Master SA | OWNER |
| `/master/homecare` | Homecare Zones | Master Homecare | OWNER |
| `/master/promo` | Promo Codes | Master Promo | OWNER |
| `/admin/users` | User Management | User Access | OWNER |
| `/admin/audit` | Audit Log | System Log | OWNER |
| `/admin/settings` | Settings | Setting | OWNER |

### Frontend Modules

```
/src
├── features/
│   ├── auth/               Login form, session management
│   ├── booking/            New booking form, search, detail, status actions
│   ├── invoice/            Invoice view, print
│   ├── schedule/           Daily schedule grid
│   ├── crm/                Customer list, customer detail
│   ├── recap/              Daily recap, monthly recap
│   ├── commission/         Therapist and SA commission views
│   ├── dashboard/          Dashboard V2 charts and KPIs
│   └── master/             All master data CRUD pages
├── components/
│   ├── ui/                 ShadCN base components
│   ├── layout/             AppShell, Sidebar, Navbar
│   ├── booking/            BookingForm, BookingCard, SearchPanel
│   ├── charts/             OmzetChart, BookingTrendChart, TypePieChart
│   └── tables/             DataTable wrappers
├── services/               API client functions (one per domain)
├── hooks/                  useAuth, useBooking, useCustomer, useDashboard
├── types/                  All TypeScript interfaces
└── utils/                  normalizePhone, parseDateValue, addMinutes
```

---

## 9. ERD / Database Schema

### Table: `users`
**Purpose:** Web app user accounts (replaces USER ACCESS sheet)
**Source of truth**

| Column | Type | Notes |
|---|---|---|
| id | UUID PK | |
| email | VARCHAR(255) UNIQUE NOT NULL | |
| password_hash | VARCHAR(255) NOT NULL | bcrypt, never plaintext |
| role | ENUM('OWNER','ADMIN','SA','THERAPIST') NOT NULL | |
| display_name | VARCHAR(100) | |
| is_active | BOOLEAN DEFAULT true | |
| last_login_at | TIMESTAMP | |
| created_at | TIMESTAMP DEFAULT NOW() | |
| updated_at | TIMESTAMP | |

**Indexes:** `email`, `role`

---

### Table: `transactions`
**Purpose:** Main ledger — operational source of truth (replaces TRANSAKSI_LOG)
**Source of truth**

| Column | Type | Notes |
|---|---|---|
| id | UUID PK | Internal DB key |
| booking_id | VARCHAR(30) UNIQUE NOT NULL | BK-YYYYMMDD-NNN |
| created_at | TIMESTAMP NOT NULL | Save timestamp |
| booking_date | DATE NOT NULL | |
| month_name | VARCHAR(20) | Derived: Indonesian month name |
| start_time | TIME NOT NULL | |
| end_time | TIME NOT NULL | Derived: start_time + duration |
| booking_type | ENUM('Inhouse','Homecare') NOT NULL | |
| service_name | VARCHAR(200) NOT NULL | |
| service_category | VARCHAR(100) | |
| therapist_name | VARCHAR(100) NOT NULL | |
| parent_name | VARCHAR(200) NOT NULL | |
| phone | VARCHAR(20) NOT NULL | Normalized to 62xxx format |
| child_name | VARCHAR(200) NOT NULL | |
| child_age | VARCHAR(50) | e.g. "1 Bulan", "12 Bulan" |
| address | TEXT | |
| list_price | DECIMAL(15,2) DEFAULT 0 | |
| discount_code | VARCHAR(50) DEFAULT 'NONE' | |
| discount_value | DECIMAL(15,2) DEFAULT 0 | |
| transport_area | VARCHAR(100) DEFAULT 'NONE' | |
| transport_fee | DECIMAL(15,2) DEFAULT 0 | |
| grand_total | DECIMAL(15,2) NOT NULL | |
| deposit_amount | DECIMAL(15,2) DEFAULT 0 | |
| remaining_balance | DECIMAL(15,2) DEFAULT 0 | |
| payment_method | VARCHAR(50) | |
| payment_status | ENUM('Belum Bayar','DP','Lunas') DEFAULT 'Belum Bayar' | |
| booking_status | ENUM('Active','Done','Cancelled') DEFAULT 'Active' | |
| service_done_status | ENUM('PENDING','ONGOING','DONE') DEFAULT 'PENDING' | |
| notes | TEXT | |
| therapist_fee | DECIMAL(15,2) DEFAULT 0 | |
| admin_fee | DECIMAL(15,2) DEFAULT 0 | |
| record_status | ENUM('Active','Archived') DEFAULT 'Active' | |
| month_num | SMALLINT | Derived: 1–12 |
| year_num | SMALLINT | Derived: e.g. 2026 |
| created_by_user_id | UUID FK → users.id | |

**Indexes:** `booking_id`, `booking_date`, `therapist_name`, `phone`, `payment_status`, `service_done_status`, `record_status`, `(booking_date, therapist_name)` composite for conflict detection

---

### Table: `customers`
**Purpose:** CRM — derived from transaction history but persisted for quick lookup (replaces CRM PELANGGAN)
**Derived + persisted**

| Column | Type | Notes |
|---|---|---|
| id | UUID PK | |
| customer_id | VARCHAR(10) UNIQUE NOT NULL | L0001 format |
| parent_name | VARCHAR(200) NOT NULL | |
| phone | VARCHAR(20) NOT NULL | Normalized |
| address | TEXT | |
| child_name | VARCHAR(200) NOT NULL | |
| child_age | VARCHAR(50) | |
| visit_count | INTEGER DEFAULT 0 | Recalculated on each booking |
| total_spending | DECIMAL(15,2) DEFAULT 0 | |
| avg_per_visit | DECIMAL(15,2) DEFAULT 0 | |
| last_visit | DATE | |
| customer_type | ENUM('Baru','Repeat','VIP') | |
| favorite_service | VARCHAR(200) | Most booked service |
| created_at | TIMESTAMP DEFAULT NOW() | |
| updated_at | TIMESTAMP | |

**Unique identity:** `(parent_name, phone, child_name)` — matches `syncCustomerByIdentity_` logic
**Indexes:** `customer_id`, `phone`, `(parent_name, phone, child_name)` composite

---

### Table: `audit_logs`
**Purpose:** Immutable audit trail for all status mutations (replaces SYSTEM LOG sheet)
**Source of truth**

| Column | Type | Notes |
|---|---|---|
| id | UUID PK | |
| action | VARCHAR(50) NOT NULL | e.g. SAVE_BOOKING, MARK_LUNAS, MARK_DONE, REVERT_STATUS |
| booking_id | VARCHAR(30) | |
| user_id | UUID FK → users.id | Performing user |
| old_value | JSONB | Previous state snapshot |
| new_value | JSONB | New state snapshot |
| target_table | VARCHAR(50) | |
| details | TEXT | |
| created_at | TIMESTAMP DEFAULT NOW() NOT NULL | |

**Indexes:** `booking_id`, `user_id`, `action`, `created_at`
**Immutable:** No UPDATE or DELETE on this table

---

### Table: `services` (MASTER_LAYANAN)
**Purpose:** Service catalog — source of truth for booking form dropdowns

| Column | Type | Notes |
|---|---|---|
| id | UUID PK | |
| service_name | VARCHAR(200) UNIQUE NOT NULL | |
| category | VARCHAR(100) | e.g. BABY, HOMECARE MOM |
| list_price | DECIMAL(15,2) NOT NULL | |
| duration_minutes | INTEGER NOT NULL | |
| therapist_fee | DECIMAL(15,2) DEFAULT 0 | |
| admin_fee | DECIMAL(15,2) DEFAULT 0 | |
| booking_types | VARCHAR(50) | Inhouse / Homecare / Both |
| is_active | BOOLEAN DEFAULT true | |
| created_at | TIMESTAMP | |
| updated_at | TIMESTAMP | |

---

### Table: `therapists` (MASTER_TERAPIS)
**Purpose:** Therapist roster

| Column | Type | Notes |
|---|---|---|
| id | UUID PK | |
| therapist_code | VARCHAR(20) UNIQUE NOT NULL | |
| therapist_name | VARCHAR(100) NOT NULL | |
| is_active | BOOLEAN DEFAULT true | Column I flag in source |
| notes | TEXT | |
| created_at | TIMESTAMP | |
| updated_at | TIMESTAMP | |

---

### Table: `sales_agents` (MASTER_SA)
**Purpose:** Sales agent roster

| Column | Type | Notes |
|---|---|---|
| id | UUID PK | |
| sa_code | VARCHAR(20) UNIQUE NOT NULL | |
| sa_name | VARCHAR(100) NOT NULL | |
| is_active | BOOLEAN DEFAULT true | Column F flag in source |
| notes | TEXT | |
| created_at | TIMESTAMP | |
| updated_at | TIMESTAMP | |

---

### Table: `homecare_zones` (MASTER_HOMECARE)
**Purpose:** Transport zone → fee mapping

| Column | Type | Notes |
|---|---|---|
| id | UUID PK | |
| zone_name | VARCHAR(100) UNIQUE NOT NULL | e.g. Zona Sedang |
| transport_fee | DECIMAL(15,2) NOT NULL | |
| is_active | BOOLEAN DEFAULT true | |

---

### Table: `promo_codes` (MASTER_PROMO)
**Purpose:** Promo/discount catalog

| Column | Type | Notes |
|---|---|---|
| id | UUID PK | |
| code | VARCHAR(50) UNIQUE NOT NULL | |
| discount_type | ENUM('fixed','percent') NOT NULL | |
| discount_value | DECIMAL(15,2) NOT NULL | |
| valid_from | DATE | |
| valid_until | DATE | |
| is_active | BOOLEAN DEFAULT true | |
| notes | TEXT | |

---

### Table: `invoices`
**Purpose:** Invoice records (derived from transactions)
**Derived**

| Column | Type | Notes |
|---|---|---|
| id | UUID PK | |
| invoice_number | VARCHAR(30) UNIQUE | INV-{booking_id} |
| booking_id | VARCHAR(30) FK → transactions.booking_id | |
| generated_at | TIMESTAMP | |
| generated_by_user_id | UUID FK → users.id | |

---

## 10. API Specification

_All endpoints require Authorization header: `Bearer <jwt>` unless marked public._
_Base path: `/api/v1`_

---

### Auth Module

#### POST `/auth/login`
- **Purpose:** Authenticate user, return JWT
- **Auth:** None (public)
- **Input:** `{ email: string, password: string }`
- **Output:** `{ token: string, user: { id, email, role, display_name } }`
- **Validation:** Email format, password min 6 chars
- **Side effects:** Update `last_login_at`; write audit log `LOGIN`
- **Error cases:** 401 invalid credentials, 429 rate limited

#### POST `/auth/logout`
- **Purpose:** Invalidate session
- **Auth:** Required
- **Side effects:** Invalidate token / clear refresh token

#### GET `/auth/me`
- **Purpose:** Return current user profile
- **Auth:** Required

---

### Bookings Module

#### POST `/bookings`
- **Purpose:** Save new booking — equivalent to `saveBookingValidated_()`
- **Auth:** Required | **Role:** OWNER, ADMIN, SA
- **Input:**
  ```json
  {
    "booking_date": "2026-03-28",
    "booking_type": "Inhouse|Homecare",
    "therapist_name": "string",
    "booking_status": "Active",
    "service_name": "string",
    "start_time": "15:00",
    "area": "string (required if Homecare)",
    "promo_code": "string|null",
    "parent_name": "string",
    "phone": "string",
    "child_name": "string",
    "child_age": "string",
    "address": "string",
    "child_weight": "number|string",
    "notes": "string",
    "payment_method": "string",
    "deposit": "number",
    "list_price": "number",
    "discount_value": "number",
    "transport_fee": "number",
    "grand_total": "number",
    "therapist_fee": "number",
    "admin_fee": "number"
  }
  ```
- **Validation:** All required fields per FR-02; area required if Homecare; conflict check
- **Side effects:**
  1. Generate booking_id (BK-YYYYMMDD-NNN, server-side, atomic)
  2. Calculate payment_status from deposit vs grand_total
  3. Write to `transactions` table
  4. Upsert `customers` table (identity = parent_name + phone + child_name)
  5. Write audit log: `SAVE_BOOKING`
- **Output:** `{ booking_id: string, payment_status: string }`

#### GET `/bookings/check-conflict`
- **Purpose:** Check therapist schedule conflict — equivalent to `checkConflictValidated_()`
- **Auth:** Required | **Role:** OWNER, ADMIN, SA
- **Input (query):** `booking_date, therapist_name, start_time, duration_minutes, exclude_booking_id?`
- **Output:** `{ conflict: boolean, conflicting_booking_id: string|null }`
- **Logic:** Same as `findConflict_()`: same date + same therapist + overlapping time, excluding Archived

#### GET `/bookings/search`
- **Purpose:** Find booking by WA or booking code — equivalent to `findCustomerValidated_()`
- **Auth:** Required | **Role:** OWNER, ADMIN, SA
- **Input (query):** `q: string` (phone or booking_id)
- **Output:** Full transaction record or null
- **Logic:**
  - If q starts with BK- (case-insensitive): find by booking_id, record_status=Active
  - Else: normalize phone, find by phone, prefer not (Lunas+DONE), else latest

#### GET `/bookings/:booking_id`
- **Purpose:** Get single booking detail
- **Auth:** Required | **Role:** OWNER, ADMIN
- **Output:** Full transaction record

#### GET `/bookings`
- **Purpose:** List bookings with filters
- **Auth:** Required | **Role:** OWNER, ADMIN
- **Input (query):** `date?, therapist?, status?, payment_status?, service_done_status?, page, per_page`

#### PATCH `/bookings/:booking_id/mark-lunas`
- **Purpose:** Mark booking as paid in full
- **Auth:** Required | **Role:** OWNER, ADMIN
- **Side effects:**
  1. Set `payment_status = 'Lunas'`, `remaining_balance = 0`
  2. Write audit log: `MARK_LUNAS`
  3. Cascade: if service_done_status=DONE, booking becomes qualified

#### PATCH `/bookings/:booking_id/mark-done`
- **Purpose:** Mark session as completed
- **Auth:** Required | **Role:** OWNER, ADMIN, THERAPIST
- **Side effects:**
  1. Set `service_done_status = 'DONE'`
  2. Write audit log: `MARK_DONE`
  3. Cascade as above

#### PATCH `/bookings/:booking_id/revert`
- **Purpose:** Revert booking to pre-closed state — equivalent to `revertBookingStatusValidated_()`
- **Auth:** Required | **Role:** OWNER, ADMIN only
- **Side effects:**
  1. Set `payment_status = 'Belum Bayar'`
  2. Set `service_done_status = 'PENDING'`
  3. Set `booking_status = 'Active'`
  4. Recalculate `remaining_balance = grand_total - deposit`
  5. Write audit log: `REVERT_STATUS` with old/new value JSON snapshot
- **Audit log:** `{ action: REVERT_STATUS, old_value: {...}, new_value: {...} }`

#### DELETE `/bookings/:booking_id` (soft delete)
- **Purpose:** Archive a booking (record_status = Archived)
- **Auth:** Required | **Role:** OWNER only
- **Side effects:** Write audit log: `ARCHIVE_BOOKING`

---

### Invoice Module

#### POST `/invoices/generate`
- **Purpose:** Generate invoice for a booking — equivalent to `generateInvoiceValidated_()`
- **Auth:** Required | **Role:** OWNER, ADMIN, SA
- **Input:** `{ booking_id: string }`
- **Output:** Full invoice data object (not PDF, that is frontend rendering)
- **Side effects:** Write invoice record to `invoices` table

#### GET `/invoices/:invoice_number`
- **Purpose:** Retrieve invoice data for display/print
- **Auth:** Required

---

### Customer (CRM) Module

#### GET `/customers`
- **Purpose:** List all customers
- **Auth:** Required | **Role:** OWNER, ADMIN
- **Input (query):** `q?, customer_type?, page, per_page`

#### GET `/customers/:customer_id`
- **Purpose:** Customer detail + full booking history
- **Auth:** Required | **Role:** OWNER, ADMIN

---

### Recap Module

#### GET `/recap/daily`
- **Purpose:** Daily summary — equivalent to `refreshRekapHarian_()`
- **Auth:** Required | **Role:** OWNER, ADMIN
- **Input (query):** `month?: 1-12, year?: YYYY`
- **Output:** Array of daily rows (date, total_booking, homecare, inhouse, gross_revenue, pending_payment, done_count, last_updated)
- **Logic:** Filter qualified bookings, enumerate all dates in range or month

#### GET `/recap/monthly`
- **Purpose:** Monthly summary — equivalent to `refreshRekapBulanan_()`
- **Auth:** Required | **Role:** OWNER, ADMIN
- **Input (query):** `year?: YYYY`
- **Output:** Array of monthly rows (month_name, year, ...all 15 columns)
- **Logic:** Filter qualified bookings, derive top_therapist, top_service, avg_ticket

---

### Dashboard Module

#### GET `/dashboard/v2`
- **Purpose:** Dashboard metrics and chart data — equivalent to `buildDashboardV2Data_()`
- **Auth:** Required | **Role:** OWNER, ADMIN
- **Input (query):** `year?: YYYY, month?: 1-12, day?: 1-31`
- **Output:**
  ```json
  {
    "metrics": { "total_booking", "omzet_closed", "homecare_closed", "inhouse_closed", "avg_ticket" },
    "top10_services": [...],
    "omzet_trend": [{ "period": "...", "value": 0 }],
    "booking_trend": [{ "period": "...", "value": 0 }],
    "type_split": { "Homecare": 0, "Inhouse": 0 },
    "available_years": [2026]
  }
  ```

#### GET `/dashboard/pending-bookings`
- **Purpose:** Pending booking list — equivalent to `refreshPendingBookingList_()`
- **Auth:** Required | **Role:** OWNER, ADMIN, SA
- **Output:** Array of `{ booking_id, payment_status, service_done_status }`

---

### Schedule Module

#### GET `/schedule`
- **Purpose:** Daily schedule view — JADWAL HARIAN
- **Auth:** Required | **Role:** OWNER, ADMIN
- **Input (query):** `date: YYYY-MM-DD`
- **Output:** All active bookings for that date, grouped by therapist

---

### Commission Module

#### GET `/commissions/therapists`
- **Purpose:** Therapist commission data — equivalent to KOMISI TERAPIS
- **Auth:** Required | **Role:** OWNER, ADMIN
- **Input (query):** `month: 1-12, year: YYYY`
- **Output:** Array per therapist: `{ therapist_code, therapist_name, session_count, therapist_fee_total, homecare_transport_total, total_commission }`
- **Logic:** Filter transactions: record_status=Active + payment_status=Lunas + service_done_status=DONE + month_num + year_num

#### GET `/commissions/sa`
- **Purpose:** SA commission data — equivalent to KOMISI SA
- **Auth:** Required | **Role:** OWNER, ADMIN
- **Input (query):** `month: 1-12, year: YYYY`
- **Output:** Array per SA: `{ sa_code, sa_name, session_count, admin_fee_total, total_commission }`

---

### Master Data Module

#### GET/POST/PUT/DELETE `/master/services`
#### GET/POST/PUT/DELETE `/master/therapists`
#### GET/POST/PUT/DELETE `/master/sa`
#### GET/POST/PUT/DELETE `/master/homecare-zones`
#### GET/POST/PUT/DELETE `/master/promo-codes`

All master data endpoints:
- **Auth:** Required | **Role:** OWNER only (writes), OWNER+ADMIN (reads)
- Standard CRUD with soft delete (is_active = false)

---

### Audit Log Module

#### GET `/audit-logs`
- **Auth:** Required | **Role:** OWNER only
- **Input (query):** `booking_id?, user_id?, action?, from_date?, to_date?, page, per_page`
- **Output:** Paginated audit records

---

### User Management Module

#### GET/POST/PUT/DELETE `/users`
- **Auth:** Required | **Role:** OWNER only
- Standard CRUD for user accounts

---

## 11. Dashboard, Summary, CRM, and Commission Logic

### Qualified Booking Filter (MUST match source exactly)
```typescript
function isQualifiedClosed(tx: Transaction): boolean {
  return (
    tx.record_status === 'Active' &&
    tx.payment_status.toLowerCase() === 'lunas' &&
    tx.service_done_status.toUpperCase() === 'DONE'
  )
}
```

### Customer CRM Upsert Logic (MUST match syncCustomerByIdentity_)
```typescript
// Identity key = (parent_name.trim(), normalizePhone(phone), child_name.trim())
// 1. Filter all Active transactions matching identity
// 2. Sum grand_total for total_spending
// 3. Count rows for visit_count
// 4. avg_per_visit = total_spending / visit_count
// 5. customer_type: 1 → 'Baru', 2-10 → 'Repeat', >10 → 'VIP'
// 6. latest = transaction with most recent (booking_date, start_time) pair
// 7. favorite_service = latest.service_name (not most frequent — matches source)
// 8. Upsert on identity key; assign customer_id L{seq} if new
```

### Daily Summary Aggregation
```typescript
// Per booking_date, for all qualified bookings:
// - total_booking: count of rows
// - homecare_count: count where booking_type.toLowerCase() = 'homecare'
// - inhouse_count: count where booking_type.toLowerCase() = 'inhouse'
// - gross_revenue: sum of grand_total
// - pending_payment: always 0 (verified from source — field reserved)
// - done_count: same as total_booking (all are DONE by definition)
```

### Monthly Summary Aggregation
```typescript
// Per (year, month), for all qualified bookings:
// - same counts as daily
// - avg_ticket: Math.round(gross_revenue / total_booking)
// - top_therapist: mode of therapist_name values; tiebreak alphabetical
// - top_therapist_qty: count of that therapist
// - jumlah_layanan: count of unique service names
// - top_service: mode of service_name; tiebreak alphabetical
// - top_service_qty: count of that service
```

### Dashboard Period Labels (from getDashboardV2PeriodLabel_)
```typescript
// If day filter active → label = 'dd/MM/yyyy'
// If month filter active (no day) → label = 'dd/MM'
// If year filter only → label = 'MMM' (abbreviated month)
// If no filter → label = 'yyyy-MM'
```

### Commission Logic
```typescript
// Therapist:
// - session_count = COUNT transactions where therapist_name=X, payment_status=Lunas, service_done_status=DONE, month_num=M, year_num=Y
// - therapist_fee_total = SUM therapist_fee for above
// - homecare_transport = SUM transport_fee for above WHERE booking_type='Homecare'
// - total = therapist_fee_total + homecare_transport

// SA:
// - session_count = COUNT transactions where record_status=Active, payment_status=Lunas, service_done_status=DONE, month_num=M, year_num=Y
// - admin_fee_total = SUM admin_fee for above
// - total = admin_fee_total
// Note: SA commission does NOT filter by sa_name in current source (all sessions counted)
// This is likely a temporary assumption — flag as open question
```

---

## 12. Security Model

### Authentication (Upgrade from Spreadsheet)

**Current system (NOT acceptable for web app):**
- Email + numeric PIN stored plaintext in USER ACCESS sheet
- Cell selection triggers actions with no real session

**Required web standard:**
- Passwords hashed with bcrypt (cost factor ≥ 12)
- JWT tokens: access token (8h) + refresh token (7d) in httpOnly cookie
- CSRF protection for state-mutating endpoints
- Rate limiting: 5 failed logins → 15-minute lockout per email

### Authorization

- All endpoints enforce role check server-side (not just client-side)
- Revert status: OWNER + ADMIN only — enforced in route middleware
- Master data writes: OWNER only
- Audit log: OWNER only
- Role stored in JWT claims; verified on every request

### Data Security

- Phone numbers: stored normalized, never logged in plaintext in audit_logs new_value
- No customer PII in URL parameters (use POST body or path ID only)
- HTTPS mandatory (Netlify provides by default)
- Database credentials in environment variables, never in source code

### Audit Requirements

Every mutation to `transactions.payment_status`, `transactions.service_done_status`, `transactions.booking_status`, `transactions.record_status` MUST produce an `audit_logs` entry with `old_value` and `new_value` JSON snapshots before and after the change.

---

## 13. External Integrations

### Current (from source files)
- **Google Sheets API** — being replaced entirely
- **WhatsApp** — phone numbers stored, no active integration (manual WA contact)
- **Timezone** — Asia/Jakarta hardcoded in all date operations

### Recommended for Phase 2
- **PDF generation** — Invoice PDF export (Puppeteer or jsPDF client-side)
- **WhatsApp Business API** — booking confirmation / reminder messages
- **Email notifications** — booking confirmation, invoice delivery

### Not in Scope (Phase 1)
- Payment gateway integration
- Online booking (customer-facing)

---

## 14. Technical Architecture

### Stack Recommendation

```
Frontend:    React 18 + Vite + TypeScript
Styling:     Tailwind CSS + shadcn/ui
State:       Zustand (client state) + TanStack Query (server state)
Routing:     TanStack Router
Charts:      Recharts (for omzet, booking trend, pie)
Forms:       React Hook Form + Zod

Backend:     Node.js + Hono (or Express) — Netlify Functions / Edge Functions
Auth:        JWT (jsonwebtoken) + bcrypt
Database:    PostgreSQL (Supabase or Neon for Netlify compatibility)
ORM:         Drizzle ORM (lightweight, TypeScript-first)
Validation:  Zod (shared with frontend)

Hosting:     Netlify (static frontend + serverless functions)
DB Hosting:  Neon.tech (serverless Postgres, free tier sufficient for this scale)
```

### Architecture Diagram (logical)

```
Browser
  └── React SPA (Netlify CDN)
        ├── TanStack Router → page components
        ├── TanStack Query → API calls (with caching)
        └── Zustand → auth state, UI state

Netlify Functions
  └── Hono app (single function entry)
        ├── /auth/*   → Auth routes
        ├── /bookings/* → Booking routes
        ├── /customers/* → CRM routes
        ├── /recap/*  → Summary routes
        ├── /dashboard/* → Dashboard routes
        ├── /commissions/* → Commission routes
        ├── /master/*  → Master data routes
        └── /audit-logs → Audit log routes

Neon PostgreSQL
  └── Tables: users, transactions, customers, audit_logs,
              services, therapists, sales_agents,
              homecare_zones, promo_codes, invoices
```

### Why This Stack

| Choice | Reason |
|---|---|
| Netlify Functions | Zero DevOps, free tier, matches stated hosting target |
| Neon PostgreSQL | Serverless Postgres, free tier, branch previews, compatible with Netlify |
| Drizzle ORM | TypeScript-native, no runtime overhead, schema-first like the spreadsheet |
| Hono | Extremely lightweight (no Express bloat), works in edge/serverless |
| TanStack Query | Eliminates manual useEffect data fetching, proper caching for summary data |
| Recharts | Most compatible with Recharts, no license issues, easy customization |
| Zod | Shared schema between frontend and backend — single source of validation truth |

### Alternative: Blink SDK (current platform)

Since this project is on Blink platform, an alternative is:
- Use `blink.db` for all database operations (Blink manages SQLite/Turso)
- Use Blink Edge Functions for server-side logic
- Use `blink.auth` for managed authentication
- Pros: Zero infrastructure setup, built-in auth, fast development
- Cons: Blink-specific lock-in, less direct PostgreSQL control

**Recommendation:** For this project, use **Blink SDK** for Phase 1 to maximize development speed on the current platform. Design domain service layer so it can be swapped to Neon+Drizzle for Phase 2 if needed.

---

## 15. Project Structure

```
/
├── public/
│   └── favicon.ico
├── src/
│   ├── main.tsx
│   ├── App.tsx
│   ├── index.css
│   ├── vite-env.d.ts
│   │
│   ├── blink/
│   │   └── client.ts              # Blink SDK init
│   │
│   ├── types/
│   │   ├── transaction.ts         # Transaction / booking types
│   │   ├── customer.ts            # Customer types
│   │   ├── master.ts              # Service, therapist, SA, zone types
│   │   ├── auth.ts                # User, session types
│   │   ├── audit.ts               # Audit log types
│   │   └── status.ts              # Status enums (matches STATUS MAP)
│   │
│   ├── utils/
│   │   ├── phoneNormalize.ts      # normalizePhone — match Apps Script exactly
│   │   ├── dateUtils.ts           # parseDateValue, formatBookingDate, addMinutes
│   │   ├── bookingCalc.ts         # grand_total, remaining_balance, payment_status calc
│   │   ├── customerUtils.ts       # customer_type logic, customer upsert prep
│   │   └── bookingIdGen.ts        # BK-YYYYMMDD-NNN generation
│   │
│   ├── hooks/
│   │   ├── useAuth.ts
│   │   ├── useBooking.ts
│   │   ├── useCustomer.ts
│   │   ├── useDashboard.ts
│   │   ├── useRecap.ts
│   │   └── useCommission.ts
│   │
│   ├── services/                  # API client layer
│   │   ├── authService.ts
│   │   ├── bookingService.ts
│   │   ├── customerService.ts
│   │   ├── dashboardService.ts
│   │   ├── recapService.ts
│   │   ├── commissionService.ts
│   │   ├── masterService.ts
│   │   └── auditService.ts
│   │
│   ├── components/
│   │   ├── ui/                    # shadcn base components
│   │   ├── layout/
│   │   │   ├── AppShell.tsx
│   │   │   ├── Sidebar.tsx
│   │   │   └── Navbar.tsx
│   │   ├── booking/
│   │   │   ├── BookingForm.tsx
│   │   │   ├── SearchPanel.tsx
│   │   │   ├── PendingList.tsx
│   │   │   └── StatusBadge.tsx
│   │   ├── charts/
│   │   │   ├── OmzetTrendChart.tsx
│   │   │   ├── BookingTrendChart.tsx
│   │   │   └── TypePieChart.tsx
│   │   └── common/
│   │       ├── ConfirmDialog.tsx
│   │       ├── RoleGuard.tsx
│   │       └── LoadingSpinner.tsx
│   │
│   └── pages/
│       ├── LoginPage.tsx
│       ├── DashboardPage.tsx
│       ├── BookingNewPage.tsx
│       ├── BookingSearchPage.tsx
│       ├── BookingDetailPage.tsx
│       ├── InvoicePage.tsx
│       ├── SchedulePage.tsx
│       ├── CrmListPage.tsx
│       ├── CrmDetailPage.tsx
│       ├── RecapDailyPage.tsx
│       ├── RecapMonthlyPage.tsx
│       ├── CommissionTherapistPage.tsx
│       ├── CommissionSAPage.tsx
│       ├── MasterServicesPage.tsx
│       ├── MasterTherapistsPage.tsx
│       ├── MasterSAPage.tsx
│       ├── MasterHomecarePage.tsx
│       ├── MasterPromoPage.tsx
│       ├── AdminUsersPage.tsx
│       ├── AdminAuditPage.tsx
│       └── SettingsPage.tsx
│
├── functions/                     # Netlify/Blink edge functions
│   ├── auth/
│   │   └── index.ts
│   ├── bookings/
│   │   └── index.ts
│   ├── customers/
│   │   └── index.ts
│   └── ...
│
├── SMARTSPADASH_BLUEPRINT.md      # This document
├── package.json
├── tailwind.config.ts
├── tsconfig.json
└── vite.config.ts
```

---

## 16. Phased Delivery Plan

### Phase 1 — Core Operations (Weeks 1–3)

**Goal:** Staff can create bookings, search, mark done/lunas, and view pending list.

Deliverables:
- [ ] Database schema created (transactions, customers, users, audit_logs, all master tables)
- [ ] Auth: login, session, logout (email+bcrypt+JWT)
- [ ] Seed: import existing TRANSAKSI_LOG data, USER ACCESS, all MASTER sheets
- [ ] API: POST /bookings, GET /bookings/search, GET /bookings/check-conflict
- [ ] API: PATCH /bookings/:id/mark-lunas, PATCH /bookings/:id/mark-done, PATCH /bookings/:id/revert
- [ ] API: GET /dashboard/pending-bookings
- [ ] Frontend: Login page, BookingNew page, BookingSearch page
- [ ] Frontend: Pending booking list panel
- [ ] Frontend: Status action buttons (Lunas, Done, Revert)
- [ ] Audit log writing for all booking mutations
- [ ] Role guard middleware (Revert = OWNER/ADMIN only)

### Phase 2 — Reporting & CRM (Weeks 4–5)

Deliverables:
- [ ] API: GET /recap/daily, GET /recap/monthly
- [ ] API: GET /customers, GET /customers/:id
- [ ] API: POST /invoices/generate, GET /invoices/:id
- [ ] Frontend: Daily Recap page, Monthly Recap page
- [ ] Frontend: CRM list and detail pages
- [ ] Frontend: Invoice view + print layout
- [ ] Customer auto-upsert verified end-to-end

### Phase 3 — Dashboard & Commissions (Weeks 6–7)

Deliverables:
- [ ] API: GET /dashboard/v2 with all filter combinations
- [ ] API: GET /commissions/therapists, GET /commissions/sa
- [ ] Frontend: Dashboard V2 page (KPI cards, all 3 charts, top 10 table, filters)
- [ ] Frontend: Commission therapist page, Commission SA page
- [ ] Frontend: Schedule/Jadwal Harian page

### Phase 4 — Master Data & Administration (Week 8)

Deliverables:
- [ ] API: Full CRUD for all master data endpoints
- [ ] API: GET /audit-logs, GET/POST/PUT/DELETE /users
- [ ] Frontend: All master data management pages
- [ ] Frontend: User management page
- [ ] Frontend: Audit log viewer

### Phase 5 — Hardening & Migration (Week 9)

Deliverables:
- [ ] Data migration script: TRANSAKSI_LOG → transactions table
- [ ] Data migration script: CRM PELANGGAN → customers table
- [ ] Data migration script: All MASTER sheets → respective tables
- [ ] Full regression test vs spreadsheet outputs
- [ ] Performance testing (concurrent booking saves, no race conditions)
- [ ] Security audit (auth bypass attempts, IDOR checks)
- [ ] Netlify deployment configuration
- [ ] Staff training documentation

---

## 17. Risks, Gaps, Assumptions, and Open Questions

### Verified Facts
- TRANSAKSI_LOG has 33 columns (verified from file header)
- STATUS MAP defines exactly 4 status domains (verified from file)
- USER ACCESS has 2 users: OWNER and ADMIN (verified from file)
- Booking ID format: BK-YYYYMMDD-NNN (verified from actual data rows)
- Qualified booking = Active + Lunas + DONE (verified from Apps Script)
- Phone normalization logic verified from Apps Script
- Customer identity = parent_name + phone + child_name (verified from Apps Script)
- Customer type: Baru/Repeat/VIP based on visit count (verified from Apps Script)
- Commission source: SUMIFS on TRANSAKSI_LOG filtered by Lunas+DONE+month+year

### Strong Inferences
- `ssdPremiumSafeBuildBookingId_` overrides `buildBookingId_` — BK prefix is current format
- `ssdPremiumUpdateServiceDoneValidated_` implements markDoneValidated_ — not in provided source
- `ssdPremiumRequireRole_` is a login/role guard module — not in provided source
- `ssdPremiumWithLock_` is a concurrency lock for multi-user edits
- `ssdPremiumAppendSystemLog_` writes to SYSTEM LOG sheet
- JADWAL HARIAN provides a schedule view of active bookings
- VALIDATION sheet contains dropdown validation lists for form fields
- MASTER_TANGGAL likely provides holiday/blocked date management
- DASHBOARD V2 DATA is a hidden helper sheet for formula linking

### Implementation Recommendations
- Replace Sheet formula-based commission with pure SQL aggregate queries
- Replace `refreshRekapHarian_` / `refreshRekapBulanan_` with on-demand API computation
- Dashboard charts: render in React (Recharts) instead of Google Charts
- Booking ID generation must use DB sequence or atomic counter to prevent duplicates
- Phone field: validate Indonesian phone format on input
- Import/seed from spreadsheet before go-live; run parallel operations for 1 week

### Temporary Assumptions (Must Verify)
- ASSUMPTION-01: SA and THERAPIST roles exist as web app roles (only OWNER+ADMIN in USER ACCESS)
- ASSUMPTION-02: SA commission counts ALL sessions, not per-SA (source formula suggests this)
- ASSUMPTION-03: `service_done_status = 'ONGOING'` is defined in STATUS MAP but no script uses it (transition to ONGOING may be unused in practice)
- ASSUMPTION-04: MASTER_LAYANAN contains therapist_fee and admin_fee columns (structure not captured in current Excel read — source logic implies it)
- ASSUMPTION-05: MASTER_TANGGAL blocks certain dates from booking (not confirmed from provided scripts)
- ASSUMPTION-06: `favorite_service` in CRM = latest booking's service_name, not most frequent (this is what syncCustomerByIdentity_ implements)

### Open Questions

| # | Question | Impact |
|---|---|---|
| OQ-01 | What is the exact structure of MASTER_LAYANAN? (therapist_fee and admin_fee per service?) | Required for booking calc |
| OQ-02 | Does SA commission filter by specific sa_code or sum all sessions? | Commission accuracy |
| OQ-03 | Is ONGOING state actually used in operations, or skip from PENDING directly to DONE? | State machine completeness |
| OQ-04 | What happens to Cancelled bookings — are they shown anywhere or permanently hidden? | Reporting scope |
| OQ-05 | Is there a multi-child-per-customer model? (same parent, multiple children) | CRM identity model |
| OQ-06 | What is the child_weight field used for (display only, or triggers any logic)? | Form validation |
| OQ-07 | Does `ssdPremiumWithLock_` indicate multi-user concurrent editing is a real problem? | Concurrency design |
| OQ-08 | Should the web app send WhatsApp confirmation messages on booking save? | Phase 1 scope |
| OQ-09 | What is the BANTUAN sheet content? (user guide — affect onboarding) | Documentation |
| OQ-10 | Are there more than 2 SA users? Is SA commission ever per-SA filtered? | Commission model |
