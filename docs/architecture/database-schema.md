# VitalSync — Database Architecture & Schema Specification

> **Companion Documents:** [README.md](../../README.md) | [project-requirements.md](../requirements/project-requirements.md)  
> Phase: Sprint 13 — Phase 2 (Database Architecture)  
> **Database Engine:** MySQL 8.0+ (`InnoDB`, `utf8mb4`, `utf8mb4_unicode_ci`)  
> **Migration Tool:** Flyway (documentation reference for `V1__init_schema.sql` — *no live backend code created in Sprint 13*)  
> Core Scope: Exactly 8 normalized core domain tables** in the primary ERD  
> **ERD Image Export: `docs/architecture/er-diagram.png` — *⏳ Pending export from Mermaid diagram below*

---

## 1. Design Principles & Approved Decisions

1. **Zero Redundant Identity Data (3NF Normalization):** All authentication and contact identity attributes (`full_name`, `email`, `phone`, `password_hash`, `role`, `is_active`) live exclusively in `users`. Role-specific tables (`patient_profiles`, `doctor_profiles`) hold only domain-specific attributes linked `1:1` via `user_id`.
2. **Surrogate Primary Keys (`BIGINT UNSIGNED AUTO_INCREMENT`):** Compact 8-byte InnoDB clustered keys maximize B-tree locality and join performance and map directly to Java `Long` IDs. *(Security note: Sequential IDs are **never** treated as security secrets; every read/write enforces JWT-based ownership checks.)*
3. **Explicit Constraints & Enums:** Statuses and controlled vocabularies use explicit MySQL 8 `ENUM` types (matching Java enums and TypeScript union types 1:1). Monetary precision (`DECIMAL(10,2)`) is used **only** for `doctor_profiles.consultation_fee`.
4. **No Hard Deletes for Clinical Entities:** Accounts are deactivated (`users.is_active = FALSE` / `doctor_profiles.approval_status = 'SUSPENDED'`) and appointments are cancelled rather than deleted, preserving clinical referential integrity via `ON DELETE RESTRICT`.
5. **Composite FK Integrity for Clinical Records:** Both `medical_records` and `prescriptions` reference `(appointment_id, patient_id, doctor_id)` against a matching `UNIQUE KEY` on `appointments`, guaranteeing **at the database level** that a record or prescription can never be misattributed to a different patient or doctor than its parent consultation.
6. **UTC Instant vs. Clinic-Local Slot Separation:** All audit/event timestamps use UTC (`TIMESTAMP`), while recurring schedules and appointment slots use `DATE` + `TIME` interpreted in the clinic's configured timezone.
7. **Plaintext Secrets Prohibited:** Only BCrypt hashes are stored in `users.password_hash`; plaintext passwords, JWTs, or refresh tokens are never stored in any core table.

---

## 2. Core 8-Table Inventory & Justification

| # | Table | Purpose & Why It Is Necessary | Estimated Growth Pattern |
| :---: | :--- | :--- | :--- |
| 1 | `users` | Single source of truth for identity, authentication, RBAC role, and account activation across all 3 roles. | Moderate (1 row per person) |
| 2 | `patient_profiles` | Stores patient-specific clinical baseline metadata (DOB, gender, blood group, allergies, emergency contact) without cluttering doctor/admin user rows. | Moderate (1:1 per `PATIENT`) |
| 3 | `doctor_profiles` | Stores physician credentials, specialization, experience, consultation fee, and Admin `approval_status` gate. | Low (1:1 per `DOCTOR`) |
| 4 | `doctor_availability` | Represents recurring weekly consultation windows and slot lengths independently of individual bookings. | Low–Moderate (3–14 rows per doctor) |
| 5 | `appointments` | Tracks every booking request and consultation lifecycle connecting patient and doctor, with concurrency-safe double-booking protection. | High (primary transactional table) |
| 6 | `medical_records` | Stores structured consultation notes (chief complaint, diagnosis, observations, treatment plan) linked strictly to an appointment. | High (≥ 1 row per completed visit) |
| 7 | `prescriptions` | Header entity representing a prescribed order issued by a doctor for a patient during a specific consultation. | High (0–1+ per completed visit) |
| 8 | `prescription_items` | Normalized `1:N` medication line items (name, dosage, frequency, duration, instructions), avoiding comma-separated strings or JSON blobs for drug data. | Very High (2–5 rows per prescription) |

> **Scope Alignment:** Exactly these **8 core domain tables** appear in the primary ERD and `V1__init_schema.sql` reference DDL. Optional security-hardening tables (`refresh_tokens`, `audit_logs`) are documented separately in [Section 11](#11-optional-security-hardening-extensions-outside-core-8-table-erd).

---

## 3. Entity Relationships & Cardinalities

| Relationship | Cardinality | Foreign Key & Rule | Rationale |
| :--- | :---: | :--- | :--- |
| `users` → `patient_profiles` | `1 : 0..1` | `patient_profiles.user_id → users.id` (`UNIQUE`, `RESTRICT`) | Only users with `role = 'PATIENT'` have a patient profile. |
| `users` → `doctor_profiles` | `1 : 0..1` | `doctor_profiles.user_id → users.id` (`UNIQUE`, `RESTRICT`) | Only users with `role = 'DOCTOR'` have a doctor profile. (`ADMIN` users have neither.) |
| `doctor_profiles` → `doctor_availability` | `1 : 0..N` | `doctor_availability.doctor_id → doctor_profiles.id` (`RESTRICT`) | Each doctor defines zero or more recurring weekly time windows. |
| `patient_profiles` → `appointments` | `1 : 0..N` | `appointments.patient_id → patient_profiles.id` (`RESTRICT`) | A patient may book multiple appointments over time. |
| `doctor_profiles` → `appointments` | `1 : 0..N` | `appointments.doctor_id → doctor_profiles.id` (`RESTRICT`) | A doctor is assigned to multiple appointments over time. |
| `appointments` → `medical_records` | `1 : 0..N` | Composite FK `(appointment_id, patient_id, doctor_id)` → `appointments(id, patient_id, doctor_id)` (`RESTRICT`) | Supports zero or more clinical notes/addenda per visit while guaranteeing exact patient & doctor match. |
| `appointments` → `prescriptions` | `1 : 0..N` | Composite FK `(appointment_id, patient_id, doctor_id)` → `appointments(id, patient_id, doctor_id)` (`RESTRICT`) | Allows a visit to have zero, one, or multiple prescriptions (e.g., separate acute/chronic orders) with guaranteed attribution. |
| `prescriptions` → `prescription_items` | `1 : 1..N`* | `prescription_items.prescription_id → prescriptions.id` (`RESTRICT`) | Every prescription contains normalized medication line items (`>= 1` enforced transactionally in the service layer). |
| `users` → `doctor_profiles` *(Approver)* | `1 : 0..N` *(Nullable)* | `doctor_profiles.approved_by_admin_id → users.id` (`SET NULL` or `RESTRICT`) | Records which `ADMIN` user last approved/rejected/suspended a doctor account for operational accountability. |

*\*SQL cannot enforce "at least 1 child row" declaratively across two tables on insert in MySQL; the `@Transactional` service method for `POST /api/prescriptions` rejects empty item arrays (`@NotEmpty`).*

---

## 4. Export-Ready Mermaid ER Diagram (8 Core Tables Only)

> **Export Instructions:** Paste the code block into [mermaid.live](https://mermaid.live), VS Code Mermaid preview, or `mmdc` (`mermaid-cli`) to export `docs/architecture/er-diagram.png` (and optional `.svg`).

```mermaid
erDiagram
    users {
        bigint_unsigned id PK
        varchar_120 full_name "NOT NULL"
        varchar_191 email UK "NOT NULL lowercase"
        varchar_255 password_hash "NOT NULL BCrypt"
        varchar_20 phone "NULL"
        enum role "PATIENT DOCTOR ADMIN"
        boolean is_active "NOT NULL default true"
        timestamp created_at "UTC"
        timestamp updated_at "UTC"
    }

    patient_profiles {
        bigint_unsigned id PK
        bigint_unsigned user_id FK,UK "1:1 to users"
        date date_of_birth "NULL"
        enum gender "MALE FEMALE OTHER PREFER_NOT_TO_SAY"
        enum blood_group "A_POS..O_NEG UNKNOWN"
        text allergies "NULL PHI"
        varchar_255 address "NULL"
        varchar_120 emergency_contact_name "NULL"
        varchar_20 emergency_contact_phone "NULL"
        timestamp created_at "UTC"
        timestamp updated_at "UTC"
    }

    doctor_profiles {
        bigint_unsigned id PK
        bigint_unsigned user_id FK,UK "1:1 to users"
        varchar_100 specialization "NOT NULL"
        varchar_64 license_number UK "NOT NULL"
        tinyint_unsigned years_experience "NOT NULL default 0"
        decimal_10_2 consultation_fee "NOT NULL >= 0"
        text bio "NULL"
        enum approval_status "PENDING APPROVED REJECTED SUSPENDED"
        bigint_unsigned approved_by_admin_id FK "NULL -> users.id"
        timestamp status_updated_at "NULL UTC"
        timestamp created_at "UTC"
        timestamp updated_at "UTC"
    }

    doctor_availability {
        bigint_unsigned id PK
        bigint_unsigned doctor_id FK "NOT NULL"
        enum day_of_week "MONDAY..SUNDAY"
        time start_time "NOT NULL clinic TZ"
        time end_time "NOT NULL > start_time"
        smallint_unsigned slot_duration_minutes "NOT NULL 10..120"
        boolean is_active "NOT NULL default true"
        timestamp created_at "UTC"
        timestamp updated_at "UTC"
    }

    appointments {
        bigint_unsigned id PK
        bigint_unsigned patient_id FK "NOT NULL"
        bigint_unsigned doctor_id FK "NOT NULL"
        date appointment_date "NOT NULL clinic TZ"
        time start_time "NOT NULL clinic TZ"
        time end_time "NOT NULL > start_time"
        enum status "PENDING CONFIRMED REJECTED CANCELLED COMPLETED"
        tinyint active_slot_key "STORED generated col"
        varchar_500 reason_for_visit "NULL"
        varchar_500 status_reason "NULL"
        bigint_unsigned cancelled_by_user_id FK "NULL -> users.id"
        timestamp cancelled_at "NULL UTC"
        bigint version "NOT NULL default 0 opt lock"
        timestamp created_at "UTC"
        timestamp updated_at "UTC"
    }

    medical_records {
        bigint_unsigned id PK
        bigint_unsigned appointment_id FK "NOT NULL composite FK"
        bigint_unsigned patient_id FK "NOT NULL composite FK"
        bigint_unsigned doctor_id FK "NOT NULL composite FK"
        varchar_255 chief_complaint "NOT NULL PHI"
        varchar_255 diagnosis "NOT NULL PHI"
        text clinical_notes "NULL PHI"
        text treatment_plan "NULL PHI"
        date follow_up_date "NULL"
        timestamp created_at "UTC"
        timestamp updated_at "UTC"
    }

    prescriptions {
        bigint_unsigned id PK
        bigint_unsigned appointment_id FK "NOT NULL composite FK"
        bigint_unsigned patient_id FK "NOT NULL composite FK"
        bigint_unsigned doctor_id FK "NOT NULL composite FK"
        enum status "ACTIVE CANCELLED"
        text general_instructions "NULL PHI"
        timestamp issued_at "NOT NULL UTC"
        timestamp created_at "UTC"
        timestamp updated_at "UTC"
    }

    prescription_items {
        bigint_unsigned id PK
        bigint_unsigned prescription_id FK "NOT NULL"
        varchar_150 medication_name "NOT NULL PHI"
        varchar_80 dosage "NOT NULL e.g. 500 mg"
        varchar_80 frequency "NOT NULL e.g. Twice daily"
        varchar_80 duration "NOT NULL e.g. 5 days"
        varchar_255 instructions "NULL e.g. After meals"
        timestamp created_at "UTC"
    }

    users ||--o| patient_profiles : "has patient profile"
    users ||--o| doctor_profiles : "has doctor profile"
    users o|--o{ doctor_profiles : "approves or suspends"
    users o|--o{ appointments : "cancels"
    doctor_profiles ||--o{ doctor_availability : "configures schedule"
    patient_profiles ||--o{ appointments : "books"
    doctor_profiles ||--o{ appointments : "is assigned"
    appointments ||--o{ medical_records : "documents visit"
    appointments ||--o{ prescriptions : "generates"
    prescriptions ||--|{ prescription_items : "contains items"
```

> *Note on diagram readability:* For visual cleanliness, `medical_records` and `prescriptions` link through `appointments` (which enforces the composite FK `(appointment_id, patient_id, doctor_id)` guaranteeing matching `patient_id` and `doctor_id`).

---

## 5. Complete Data Dictionary & Indexing Strategy

### 5.1 Table: `users`
Central identity, credential, and RBAC table shared by all roles.

| Column | SQL Type | Nullable | Default | Key / Constraint | Notes |
| :--- | :--- | :---: | :---: | :--- | :--- |
| `id` | `BIGINT UNSIGNED` | NO | `AUTO_INCREMENT` | `PRIMARY KEY` | Internal surrogate identifier. |
| `full_name` | `VARCHAR(120)` | NO | — | — | Display name; single source of truth. |
| `email` | `VARCHAR(191)` | NO | — | `UNIQUE (uq_users_email)` | Normalized lowercase; `191` fits utf8mb4 index comfortably. |
| `password_hash` | `VARCHAR(255)` | NO | — | — | BCrypt hash only (`$2a$/$2b$`); **never** plaintext. |
| `phone` | `VARCHAR(20)` | YES | `NULL` | — | E.164 format recommended (e.g., `+919876543210`). |
| `role` | `ENUM('PATIENT','DOCTOR','ADMIN')` | NO | `'PATIENT'` | — | Least-privilege default; never editable by self-service APIs. |
| `is_active` | `BOOLEAN` (`TINYINT(1)`) | NO | `TRUE` | — | Soft deactivation flag; blocks login & doctor search when `FALSE`. |
| `created_at` | `TIMESTAMP` | NO | `CURRENT_TIMESTAMP` | — | UTC audit timestamp. |
| `updated_at` | `TIMESTAMP` | NO | `CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP` | — | UTC audit timestamp. |

**Indexes on `users`:**
- `PRIMARY KEY (id)`
- `UNIQUE KEY uq_users_email (email)` — fast login lookup & duplicate prevention.
- `KEY idx_users_role_active (role, is_active)` — speeds up Admin user directory filtering & KPI counts.

---

### 5.2 Table: `patient_profiles`
Patient-specific demographics and baseline clinical metadata (`1:1` with `PATIENT` users).

| Column | SQL Type | Nullable | Default | Key / Constraint | Notes |
| :--- | :--- | :---: | :---: | :--- | :--- |
| `id` | `BIGINT UNSIGNED` | NO | `AUTO_INCREMENT` | `PRIMARY KEY` | Patient profile ID referenced by clinical tables. |
| `user_id` | `BIGINT UNSIGNED` | NO | — | `UNIQUE`, `FK → users.id` (`RESTRICT`) | Enforces strict `1:1` relationship with `users`. |
| `date_of_birth` | `DATE` | YES | `NULL` | — | Calendar date (timezone-independent). |
| `gender` | `ENUM('MALE','FEMALE','OTHER','PREFER_NOT_TO_SAY')` | YES | `NULL` | — | Optional demographic field. |
| `blood_group` | `ENUM('A_POS','A_NEG','B_POS','B_NEG','AB_POS','AB_NEG','O_POS','O_NEG','UNKNOWN')` | NO | `'UNKNOWN'` | — | Controlled vocabulary matching Java/TS enums. |
| `allergies` | `TEXT` | YES | `NULL` | — | **PHI** — patient-reported allergies. |
| `address` | `VARCHAR(255)` | YES | `NULL` | — | Residential mailing address. |
| `emergency_contact_name` | `VARCHAR(120)` | YES | `NULL` | — | Emergency contact person. |
| `emergency_contact_phone` | `VARCHAR(20)` | YES | `NULL` | — | E.164 format recommended. |
| `created_at` | `TIMESTAMP` | NO | `CURRENT_TIMESTAMP` | — | UTC audit timestamp. |
| `updated_at` | `TIMESTAMP` | NO | `CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP` | — | UTC audit timestamp. |

**Indexes on `patient_profiles`:**
- `PRIMARY KEY (id)`
- `UNIQUE KEY uq_patient_profiles_user_id (user_id)` — fast `GET /api/patients/me` lookup via JWT `userId`.

---

### 5.3 Table: `doctor_profiles`
Physician credentials, fee metadata, and Admin approval gate (`1:1` with `DOCTOR` users).

| Column | SQL Type | Nullable | Default | Key / Constraint | Notes |
| :--- | :--- | :---: | :---: | :--- | :--- |
| `id` | `BIGINT UNSIGNED` | NO | `AUTO_INCREMENT` | `PRIMARY KEY` | Doctor profile ID referenced by schedules & bookings. |
| `user_id` | `BIGINT UNSIGNED` | NO | — | `UNIQUE`, `FK → users.id` (`RESTRICT`) | Enforces strict `1:1` relationship with `users`. |
| `specialization` | `VARCHAR(100)` | NO | — | — | e.g., `Cardiology`, `Dermatology`, `General Medicine`. |
| `license_number` | `VARCHAR(64)` | NO | — | `UNIQUE (uq_doctor_license_number)` | Medical registration/license ID; prevents duplicates. |
| `years_experience` | `TINYINT UNSIGNED` | NO | `0` | `CHECK (years_experience <= 80)` | Sanity bound on numeric experience. |
| `consultation_fee` | `DECIMAL(10,2)` | NO | `0.00` | `CHECK (consultation_fee >= 0.00)` | **Only monetary column in schema** — exact fixed-point decimal. |
| `bio` | `TEXT` | YES | `NULL` | — | Public doctor summary displayed on booking page. |
| `approval_status` | `ENUM('PENDING','APPROVED','REJECTED','SUSPENDED')` | NO | `'PENDING'` | — | Admin credentialing gate (BR-03). |
| `approved_by_admin_id` | `BIGINT UNSIGNED` | YES | `NULL` | `FK → users.id` (`ON DELETE SET NULL`) | Tracks which Admin made the latest approval decision. |
| `status_updated_at` | `TIMESTAMP` | YES | `NULL` | — | UTC timestamp of last approval status change. |
| `created_at` | `TIMESTAMP` | NO | `CURRENT_TIMESTAMP` | — | UTC audit timestamp. |
| `updated_at` | `TIMESTAMP` | NO | `CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP` | — | UTC audit timestamp. |

**Indexes on `doctor_profiles`:**
- `PRIMARY KEY (id)`
- `UNIQUE KEY uq_doctor_profiles_user_id (user_id)`
- `UNIQUE KEY uq_doctor_license_number (license_number)`
- `KEY idx_doctor_approval_spec (approval_status, specialization)` — accelerates `GET /api/doctors?specialization=...` (which always filters `approval_status = 'APPROVED'`) and Admin pending queue.
- `KEY idx_doctor_approved_by (approved_by_admin_id)` — supports FK integrity checks.

---

### 5.4 Table: `doctor_availability`
Recurring weekly consultation windows configured by each doctor.

| Column | SQL Type | Nullable | Default | Key / Constraint | Notes |
| :--- | :--- | :---: | :---: | :--- | :--- |
| `id` | `BIGINT UNSIGNED` | NO | `AUTO_INCREMENT` | `PRIMARY KEY` | Availability window ID. |
| `doctor_id` | `BIGINT UNSIGNED` | NO | — | `FK → doctor_profiles.id` (`RESTRICT`) | Owning doctor. |
| `day_of_week` | `ENUM('MONDAY','TUESDAY','WEDNESDAY','THURSDAY','FRIDAY','SATURDAY','SUNDAY')` | NO | — | — | Aligns with `java.time.DayOfWeek`. |
| `start_time` | `TIME` | NO | — | `CHECK (start_time < end_time)` | Clinic-local wall-clock start. |
| `end_time` | `TIME` | NO | — | — | Clinic-local wall-clock end. |
| `slot_duration_minutes` | `SMALLINT UNSIGNED` | NO | `30` | `CHECK (slot_duration_minutes BETWEEN 10 AND 120)` | Discrete bookable slot step (e.g., 15, 30, 45 min). |
| `is_active` | `BOOLEAN` (`TINYINT(1)`) | NO | `TRUE` | — | Allows temporarily pausing a window without deleting history. |
| `created_at` | `TIMESTAMP` | NO | `CURRENT_TIMESTAMP` | — | UTC audit timestamp. |
| `updated_at` | `TIMESTAMP` | NO | `CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP` | — | UTC audit timestamp. |

**Indexes on `doctor_availability`:**
- `PRIMARY KEY (id)`
- `UNIQUE KEY uq_doctor_availability_window (doctor_id, day_of_week, start_time, end_time)`
- `KEY idx_availability_doctor_day_active (doctor_id, day_of_week, is_active)` — fast slot generation & booking validation.

*(Note: Overlapping windows like `09:00–12:00` and `11:00–14:00` on the same weekday are rejected transactionally in the service layer while holding a `FOR UPDATE` lock on `doctor_profiles`.)*

---

### 5.5 Table: `appointments`
Core scheduling table linking patients and doctors, hardened against double-booking and lost updates.

| Column | SQL Type | Nullable | Default | Key / Constraint | Notes |
| :--- | :--- | :---: | :---: | :--- | :--- |
| `id` | `BIGINT UNSIGNED` | NO | `AUTO_INCREMENT` | `PRIMARY KEY` | Appointment ID. |
| `patient_id` | `BIGINT UNSIGNED` | NO | — | `FK → patient_profiles.id` (`RESTRICT`) | Immutable after creation. |
| `doctor_id` | `BIGINT UNSIGNED` | NO | — | `FK → doctor_profiles.id` (`RESTRICT`) | Immutable after creation. |
| `appointment_date` | `DATE` | NO | — | — | Clinic-local calendar date. |
| `start_time` | `TIME` | NO | — | `CHECK (start_time < end_time)` | Clinic-local slot start time. |
| `end_time` | `TIME` | NO | — | — | Clinic-local slot end time. |
| `status` | `ENUM('PENDING','CONFIRMED','REJECTED','CANCELLED','COMPLETED')` | NO | `'PENDING'` | — | State machine enforced in service layer (Section 7). |
| `active_slot_key` | `TINYINT` | YES | *Generated* | `STORED` generated col | `1` when `status IN ('PENDING','CONFIRMED')`, else `NULL`. |
| `reason_for_visit` | `VARCHAR(500)` | YES | `NULL` | — | **PHI** — brief symptom/visit purpose from patient. |
| `status_reason` | `VARCHAR(500)` | YES | `NULL` | — | Optional rejection or cancellation reason. |
| `cancelled_by_user_id` | `BIGINT UNSIGNED` | YES | `NULL` | `FK → users.id` (`ON DELETE SET NULL`) | Populated when `status = 'CANCELLED'`. |
| `cancelled_at` | `TIMESTAMP` | YES | `NULL` | — | UTC timestamp when cancelled. |
| `version` | `BIGINT` | NO | `0` | — | JPA `@Version` optimistic lock column for status updates. |
| `created_at` | `TIMESTAMP` | NO | `CURRENT_TIMESTAMP` | — | UTC audit timestamp. |
| `updated_at` | `TIMESTAMP` | NO | `CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP` | — | UTC audit timestamp. |

**Indexes on `appointments`:**
- `PRIMARY KEY (id)`
- `UNIQUE KEY uq_appointments_active_slot (doctor_id, appointment_date, start_time, active_slot_key)` — **DB-level double-booking guard** (see Section 6).
- `UNIQUE KEY uq_appointments_id_patient_doctor (id, patient_id, doctor_id)` — **target for composite FKs** from `medical_records` and `prescriptions`.
- `KEY idx_appointments_doctor_date_status (doctor_id, appointment_date, status)` — doctor agenda & overlap checks.
- `KEY idx_appointments_patient_date_status (patient_id, appointment_date, status)` — patient upcoming/history queries.
- `KEY idx_appointments_status_date (status, appointment_date)` — Admin operational analytics & status filtering.
- `KEY idx_appointments_cancelled_by (cancelled_by_user_id)` — FK index.

---

### 5.6 Table: `medical_records`
Clinical encounter documentation authored by the assigned doctor (`PHI` table).

| Column | SQL Type | Nullable | Default | Key / Constraint | Notes |
| :--- | :--- | :---: | :---: | :--- | :--- |
| `id` | `BIGINT UNSIGNED` | NO | `AUTO_INCREMENT` | `PRIMARY KEY` | Medical record ID. |
| `appointment_id` | `BIGINT UNSIGNED` | NO | — | Composite `FK` → `appointments` | Guarantees valid visit linkage. |
| `patient_id` | `BIGINT UNSIGNED` | NO | — | Composite `FK` → `appointments` | Matches `appointments.patient_id` guaranteed by DB. |
| `doctor_id` | `BIGINT UNSIGNED` | NO | — | Composite `FK` → `appointments` | Matches `appointments.doctor_id` guaranteed by DB. |
| `chief_complaint` | `VARCHAR(255)` | NO | — | — | **PHI** — primary presenting issue. |
| `diagnosis` | `VARCHAR(255)` | NO | — | — | **PHI** — clinical assessment / diagnosis. |
| `clinical_notes` | `TEXT` | YES | `NULL` | — | **PHI** — examination findings & observations. |
| `treatment_plan` | `TEXT` | YES | `NULL` | — | **PHI** — recommended care plan / lifestyle advice. |
| `follow_up_date` | `DATE` | YES | `NULL` | — | Optional recommended follow-up date. |
| `created_at` | `TIMESTAMP` | NO | `CURRENT_TIMESTAMP` | — | UTC audit timestamp. |
| `updated_at` | `TIMESTAMP` | NO | `CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP` | — | UTC audit timestamp. |

**Indexes on `medical_records`:**
- `PRIMARY KEY (id)`
- `KEY idx_med_records_patient_created (patient_id, created_at DESC)` — fast reverse-chronological patient timeline (`GET /api/medical-records/my`).
- `KEY idx_med_records_doctor_created (doctor_id, created_at DESC)` — doctor authored record queries.
- `KEY idx_med_records_appt_composite (appointment_id, patient_id, doctor_id)` — backs the composite FK cleanly.

---

### 5.7 Table: `prescriptions`
Prescription header issued by the assigned doctor during or after a consultation (`PHI` table).

| Column | SQL Type | Nullable | Default | Key / Constraint | Notes |
| :--- | :--- | :---: | :---: | :--- | :--- |
| `id` | `BIGINT UNSIGNED` | NO | `AUTO_INCREMENT` | `PRIMARY KEY` | Prescription header ID. |
| `appointment_id` | `BIGINT UNSIGNED` | NO | — | Composite `FK` → `appointments` | Guarantees valid visit linkage. |
| `patient_id` | `BIGINT UNSIGNED` | NO | — | Composite `FK` → `appointments` | Matches `appointments.patient_id` guaranteed by DB. |
| `doctor_id` | `BIGINT UNSIGNED` | NO | — | Composite `FK` → `appointments` | Matches `appointments.doctor_id` guaranteed by DB. |
| `status` | `ENUM('ACTIVE','CANCELLED')` | NO | `'ACTIVE'` | — | Allows voiding an erroneous prescription without deleting history. |
| `general_instructions` | `TEXT` | YES | `NULL` | — | **PHI** — overall regimen guidance/warnings. |
| `issued_at` | `TIMESTAMP` | NO | `CURRENT_TIMESTAMP` | — | UTC timestamp when issued. |
| `created_at` | `TIMESTAMP` | NO | `CURRENT_TIMESTAMP` | — | UTC audit timestamp. |
| `updated_at` | `TIMESTAMP` | NO | `CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP` | — | UTC audit timestamp. |

**Indexes on `prescriptions`:**
- `PRIMARY KEY (id)`
- `KEY idx_prescriptions_patient_issued (patient_id, issued_at DESC)` — patient prescription history (`GET /api/prescriptions/my`).
- `KEY idx_prescriptions_doctor_issued (doctor_id, issued_at DESC)` — doctor authored prescriptions (`GET /api/prescriptions/my`).
- `KEY idx_prescriptions_appt_composite (appointment_id, patient_id, doctor_id)` — backs the composite FK cleanly.

---

### 5.8 Table: `prescription_items`
Normalized medication line items belonging to a single prescription (`PHI` table).

| Column | SQL Type | Nullable | Default | Key / Constraint | Notes |
| :--- | :--- | :---: | :---: | :--- | :--- |
| `id` | `BIGINT UNSIGNED` | NO | `AUTO_INCREMENT` | `PRIMARY KEY` | Line item ID. |
| `prescription_id` | `BIGINT UNSIGNED` | NO | — | `FK → prescriptions.id` (`RESTRICT`) | Parent prescription header. |
| `medication_name` | `VARCHAR(150)` | NO | — | — | **PHI** — generic or brand drug name. |
| `dosage` | `VARCHAR(80)` | NO | — | — | e.g., `500 mg`, `10 mL`, `1 tablet`. |
| `frequency` | `VARCHAR(80)` | NO | — | — | e.g., `Twice daily`, `Every 8 hours`. |
| `duration` | `VARCHAR(80)` | NO | — | — | e.g., `5 days`, `4 weeks`. |
| `instructions` | `VARCHAR(255)` | YES | `NULL` | — | e.g., `Take after food`, `Avoid alcohol`. |
| `created_at` | `TIMESTAMP` | NO | `CURRENT_TIMESTAMP` | — | UTC audit timestamp. |

**Indexes on `prescription_items`:**
- `PRIMARY KEY (id)`
- `KEY idx_prescription_items_rx_id (prescription_id)` — fast fetch of all items for a prescription header.

---

## 6. Concurrency-Safe Anti-Double-Booking Design

Preventing double-booking requires **defense in depth** across **both** the Spring Boot transaction layer and the MySQL 8 storage engine.

### 6.1 Why a Plain `UNIQUE(doctor_id, appointment_date, start_time)` Fails
If a patient cancels a 10:00 AM appointment (`status = 'CANCELLED'`), retaining that row for audit history would **permanently block** any future patient from booking 10:00 AM under a naive unique constraint.

### 6.2 Solution Layer 1 — MySQL 8 Generated Column + Partial-Style Unique Key
MySQL 8 does not support PostgreSQL-style partial unique indexes (`WHERE status IN (...)`), so `appointments` defines a **`STORED` generated column**:

```sql
active_slot_key TINYINT AS (
    CASE
        WHEN status IN ('PENDING', 'CONFIRMED') THEN 1
        ELSE NULL
    END
) STORED,
CONSTRAINT uq_appointments_active_slot
    UNIQUE KEY (doctor_id, appointment_date, start_time, active_slot_key)
```

- **How it works:** In InnoDB, `NULL` values are treated as distinct inside a `UNIQUE` index.
  - Active bookings (`PENDING` or `CONFIRMED`) evaluate `active_slot_key = 1` → **cannot collide**; second concurrent insert fails immediately with MySQL error `1062` (`ER_DUP_ENTRY`), which Spring Boot maps to `409 Conflict` (`SLOT_ALREADY_BOOKED`).
  - Terminal rows (`REJECTED`, `CANCELLED`, `COMPLETED`) evaluate `active_slot_key = NULL` → **history is preserved**, and cancelled/rejected slots immediately become bookable again.
- **Note on `COMPLETED` slots:** A past completed slot cannot be rebooked anyway because booking validation enforces **no past dates/times (BR-06)**.

### 6.3 Solution Layer 2 — Transactional Pessimistic Row Lock (Handles Partial Overlaps)
A unique key on exact `start_time` alone cannot catch **partial overlaps** if a doctor changes `slot_duration_minutes` (e.g., an existing `09:00–09:45` booking vs. a new `09:30–10:00` request). Inside `POST /api/appointments` (`@Transactional`):

```sql
-- Step 1: Serialize bookings per doctor via pessimistic row lock (prevents race windows)
SELECT dp.id, dp.approval_status, u.is_active
FROM doctor_profiles dp
JOIN users u ON u.id = dp.user_id
WHERE dp.id = :doctorId
FOR UPDATE;

-- Step 2: Verify doctor is APPROVED and active (BR-03), date/time is in the future (BR-06),
--         and requested slot aligns with an active doctor_availability window.

-- Step 3: Check overlapping active intervals while lock is held
SELECT EXISTS (
    SELECT 1
    FROM appointments a
    WHERE a.doctor_id = :doctorId
      AND a.appointment_date = :appointmentDate
      AND a.status IN ('PENDING', 'CONFIRMED')
      AND a.start_time < :requestedEndTime
      AND a.end_time   > :requestedStartTime
) AS has_overlap;

-- Step 4: If no overlap, INSERT appointment with status = 'PENDING'.
--         Catch DataIntegrityViolationException (uq_appointments_active_slot) -> 409 Conflict.
```

### 6.4 Solution Layer 3 — Optimistic Locking on Status Transitions (`@Version`)
When two actors act on the same appointment simultaneously (e.g., patient cancels while doctor approves), JPA's `@Version` (`appointments.version`) ensures the second update fails cleanly with `OptimisticLockingFailureException` → `409 Conflict` instead of silently overwriting state.

> **Trade-off Accepted:** Locking the `doctor_profiles` row serializes concurrent booking attempts *for the same doctor* (microseconds per transaction), with zero contention across different doctors—ideal for outpatient EHR workloads and far simpler/safer than distributed Redis locks in a single-database architecture.

---

## 7. Appointment Lifecycle & Database Validation Rules

### 7.1 Valid State Transitions
```text
                   ┌── approve (DOCTOR) ──► CONFIRMED ── complete (DOCTOR) ──► COMPLETED (terminal)
                   │                            │
(new) ──► PENDING ─┼── reject  (DOCTOR) ──► REJECTED (terminal)
                   │                            │
                   └── cancel  (PATIENT/        │
                                DOCTOR/ADMIN) ◄─┴── cancel (PATIENT/DOCTOR/ADMIN)
                                    │
                                    ▼
                                CANCELLED (terminal)
```

### 7.2 Validation Rules Checklist
| Rule | Enforced Layer | Failure Response |
| :--- | :--- | :--- |
| `start_time < end_time` | MySQL `CHECK` + Bean Validation + Zod | `400 Bad Request` |
| `slot_duration_minutes BETWEEN 10 AND 120` | MySQL `CHECK` + Bean Validation + Zod | `400 Bad Request` |
| `consultation_fee >= 0.00` | MySQL `CHECK` + Bean Validation | `400 Bad Request` |
| Target doctor is `APPROVED` and `users.is_active = TRUE` | Service Layer (inside `FOR UPDATE` lock) | `422 Unprocessable Entity` |
| Slot date/time is strictly in the future (clinic TZ → UTC instant check) | Service Layer + Zod | `400 Bad Request` |
| Slot falls inside an active `doctor_availability` row & aligns to `slot_duration_minutes` | Service Layer | `422 Unprocessable Entity` |
| No overlapping `PENDING`/`CONFIRMED` booking | Service Layer (`FOR UPDATE`) + `uq_appointments_active_slot` | `409 Conflict` |
| No transition out of `REJECTED` / `CANCELLED` / `COMPLETED` | Service Layer state guard | `400 Bad Request` / `422` |
| `medical_records` / `prescriptions` match appointment's `patient_id` & `doctor_id` | Composite FK + Service Layer | `403` / `422` |
| `prescriptions` contains ≥ 1 `prescription_items` row | `@NotEmpty` + `@Transactional` Service | `400 Bad Request` |

---

## 8. UTC Storage & Clinic Timezone Handling

Mixing wall-clock scheduling times and absolute timestamps causes subtle DST/offset bugs. VitalSync separates them cleanly:

| Column Category | SQL Type | Storage Semantics | Examples |
| :--- | :--- | :--- | :--- |
| **Audit & Event Instants** | `TIMESTAMP` | Stored **in UTC** by MySQL (`session time_zone = '+00:00'`, Spring JDBC URL `serverTimezone=UTC`). | `created_at`, `updated_at`, `issued_at`, `cancelled_at`, `status_updated_at` |
| **Recurring Weekly Schedule** | `ENUM` (`day_of_week`) + `TIME` | Clinic-local wall-clock time (e.g., Monday `09:00:00`–`13:00:00`). | `doctor_availability.start_time`, `end_time` |
| **Booked Consultation Slot** | `DATE` + `TIME` | Clinic-local calendar date & wall-clock time matching `doctor_availability` directly. | `appointments.appointment_date`, `start_time`, `end_time` |
| **Pure Calendar Dates** | `DATE` | Timezone-independent date. | `patient_profiles.date_of_birth`, `medical_records.follow_up_date` |

**Future-Check Rule (BR-06):** Backend converts `(appointment_date, start_time)` using `ZoneId.of(appProperties.clinicTimezone())` (default configurable via env var `CLINIC_TIMEZONE`, e.g., `Asia/Kolkata`) into an `Instant` and verifies `slotInstant.isAfter(Instant.now())`. API responses serialize event instants in ISO-8601 UTC (`2026-12-29T10:30:00Z`) and slot fields explicitly (`appointmentDate: "2027-01-10"`, `startTime: "09:30:00"`, `clinicTimezone: "Asia/Kolkata"`).

> **Note:** In a future P2 multi-branch expansion, a `clinic_timezone` column would move to a `clinics` / `doctor_profiles` table. Keeping a single configured timezone fits single-clinic MVP scope cleanly.

---

## 9. Patient Data Ownership & Doctor Authorization Queries

Every protected endpoint extracts `currentUserId` and `currentRole` strictly from the verified JWT in Spring `SecurityContextHolder`—**never** from client-supplied `userId`/`patientId` on `/my` routes.

### 9.1 Patient Self-Access Pattern (Zero IDOR)
```sql
-- GET /api/medical-records/my (PATIENT only)
SELECT mr.*
FROM medical_records mr
JOIN patient_profiles pp ON pp.id = mr.patient_id
WHERE pp.user_id = :currentUserId
ORDER BY mr.created_at DESC;

-- GET /api/prescriptions/my (PATIENT only)
SELECT p.*
FROM prescriptions p
JOIN patient_profiles pp ON pp.id = p.patient_id
WHERE pp.user_id = :currentUserId
ORDER BY p.issued_at DESC;
```
*If a patient requests a specific record or appointment ID owned by another patient, the query returns 0 rows or fails the ownership check → `403 Forbidden` (or `404` where hiding existence is preferred).*

### 9.2 Doctor Authorized Clinical Access Pattern (BR-08)
```sql
-- Check whether the authenticated doctor has an authorized relationship with :targetPatientId
SELECT EXISTS (
    SELECT 1
    FROM appointments a
    JOIN doctor_profiles dp ON dp.id = a.doctor_id
    WHERE dp.user_id   = :currentUserId
      AND a.patient_id = :targetPatientId
      AND a.status IN ('CONFIRMED', 'COMPLETED')
) AS is_authorized;
```
- **Creating a medical record or prescription:** Service verifies `appointment.doctor.userId == currentUserId` AND `appointment.status IN ('CONFIRMED', 'COMPLETED')`, and populates `patient_id` and `doctor_id` directly from the loaded `Appointment` entity (never blindly trusting request body IDs).

### 9.3 Admin Least-Privilege Boundary (BR-11)
```sql
-- GET /api/admin/users (ADMIN only — intentionally excludes allergies, diagnoses, medications)
SELECT u.id, u.full_name, u.email, u.phone, u.role, u.is_active,
       dp.id AS doctor_profile_id, dp.specialization, dp.approval_status, u.created_at
FROM users u
LEFT JOIN doctor_profiles dp ON dp.user_id = u.id
ORDER BY u.created_at DESC;
```

---

## 10. Complete MySQL 8-Compatible Reference DDL (`V1__init_schema.sql`)

> **Documentation Only:** This SQL script is the blueprint for Sprint 14's Flyway migration `src/main/resources/db/migration/V1__init_schema.sql`. It is **not** executed or placed in an application codebase during Sprint 13.

```sql
-- ============================================================================
-- VitalSync EHR — Core Schema Reference DDL (MySQL 8.0.16+, InnoDB, utf8mb4)
-- Planned Flyway Location (Sprint 14): db/migration/V1__init_schema.sql
-- Scope: Exactly 8 core domain tables (zero optional extension tables here)
-- ============================================================================

SET NAMES utf8mb4;
SET time_zone = '+00:00';

-- 1. USERS (Single source of truth for identity, auth & RBAC)
CREATE TABLE users (
    id              BIGINT UNSIGNED     NOT NULL AUTO_INCREMENT,
    full_name       VARCHAR(120)        NOT NULL,
    email           VARCHAR(191)        NOT NULL,
    password_hash   VARCHAR(255)        NOT NULL,
    phone           VARCHAR(20)         NULL,
    role            ENUM('PATIENT','DOCTOR','ADMIN') NOT NULL DEFAULT 'PATIENT',
    is_active       BOOLEAN             NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMP           NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at      TIMESTAMP           NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,

    CONSTRAINT pk_users PRIMARY KEY (id),
    CONSTRAINT uq_users_email UNIQUE (email),
    INDEX idx_users_role_active (role, is_active)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- 2. PATIENT_PROFILES (1:1 extension for PATIENT users)
CREATE TABLE patient_profiles (
    id                       BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
    user_id                  BIGINT UNSIGNED NOT NULL,
    date_of_birth            DATE            NULL,
    gender                   ENUM('MALE','FEMALE','OTHER','PREFER_NOT_TO_SAY') NULL,
    blood_group              ENUM('A_POS','A_NEG','B_POS','B_NEG','AB_POS','AB_NEG','O_POS','O_NEG','UNKNOWN') NOT NULL DEFAULT 'UNKNOWN',
    allergies                TEXT            NULL,
    address                  VARCHAR(255)    NULL,
    emergency_contact_name   VARCHAR(120)    NULL,
    emergency_contact_phone  VARCHAR(20)     NULL,
    created_at               TIMESTAMP       NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at               TIMESTAMP       NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,

    CONSTRAINT pk_patient_profiles PRIMARY KEY (id),
    CONSTRAINT uq_patient_profiles_user_id UNIQUE (user_id),
    CONSTRAINT fk_patient_profiles_user
        FOREIGN KEY (user_id) REFERENCES users (id)
        ON DELETE RESTRICT ON UPDATE RESTRICT
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- 3. DOCTOR_PROFILES (1:1 extension for DOCTOR users + Admin approval gate)
CREATE TABLE doctor_profiles (
    id                      BIGINT UNSIGNED  NOT NULL AUTO_INCREMENT,
    user_id                 BIGINT UNSIGNED  NOT NULL,
    specialization          VARCHAR(100)     NOT NULL,
    license_number          VARCHAR(64)      NOT NULL,
    years_experience        TINYINT UNSIGNED NOT NULL DEFAULT 0,
    consultation_fee        DECIMAL(10, 2)   NOT NULL DEFAULT 0.00,
    bio                     TEXT             NULL,
    approval_status         ENUM('PENDING','APPROVED','REJECTED','SUSPENDED') NOT NULL DEFAULT 'PENDING',
    approved_by_admin_id    BIGINT UNSIGNED  NULL,
    status_updated_at       TIMESTAMP        NULL,
    created_at              TIMESTAMP        NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at              TIMESTAMP        NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,

    CONSTRAINT pk_doctor_profiles PRIMARY KEY (id),
    CONSTRAINT uq_doctor_profiles_user_id UNIQUE (user_id),
    CONSTRAINT uq_doctor_license_number UNIQUE (license_number),
    CONSTRAINT chk_doctor_experience CHECK (years_experience <= 80),
    CONSTRAINT chk_doctor_consultation_fee CHECK (consultation_fee >= 0.00),
    CONSTRAINT fk_doctor_profiles_user
        FOREIGN KEY (user_id) REFERENCES users (id)
        ON DELETE RESTRICT ON UPDATE RESTRICT,
    CONSTRAINT fk_doctor_profiles_approved_by
        FOREIGN KEY (approved_by_admin_id) REFERENCES users (id)
        ON DELETE SET NULL ON UPDATE RESTRICT,
    INDEX idx_doctor_approval_spec (approval_status, specialization),
    INDEX idx_doctor_approved_by (approved_by_admin_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- 4. DOCTOR_AVAILABILITY (Recurring weekly schedule windows)
CREATE TABLE doctor_availability (
    id                      BIGINT UNSIGNED   NOT NULL AUTO_INCREMENT,
    doctor_id               BIGINT UNSIGNED   NOT NULL,
    day_of_week             ENUM('MONDAY','TUESDAY','WEDNESDAY','THURSDAY','FRIDAY','SATURDAY','SUNDAY') NOT NULL,
    start_time              TIME              NOT NULL,
    end_time                TIME              NOT NULL,
    slot_duration_minutes   SMALLINT UNSIGNED NOT NULL DEFAULT 30,
    is_active               BOOLEAN           NOT NULL DEFAULT TRUE,
    created_at              TIMESTAMP         NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at              TIMESTAMP         NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,

    CONSTRAINT pk_doctor_availability PRIMARY KEY (id),
    CONSTRAINT uq_doctor_availability_window UNIQUE (doctor_id, day_of_week, start_time, end_time),
    CONSTRAINT chk_availability_time_range CHECK (start_time < end_time),
    CONSTRAINT chk_availability_slot_duration CHECK (slot_duration_minutes BETWEEN 10 AND 120),
    CONSTRAINT fk_doctor_availability_doctor
        FOREIGN KEY (doctor_id) REFERENCES doctor_profiles (id)
        ON DELETE RESTRICT ON UPDATE RESTRICT,
    INDEX idx_availability_doctor_day_active (doctor_id, day_of_week, is_active)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- 5. APPOINTMENTS (Scheduling core with anti-double-booking generated column)
CREATE TABLE appointments (
    id                      BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
    patient_id              BIGINT UNSIGNED NOT NULL,
    doctor_id               BIGINT UNSIGNED NOT NULL,
    appointment_date        DATE            NOT NULL,
    start_time              TIME            NOT NULL,
    end_time                TIME            NOT NULL,
    status                  ENUM('PENDING','CONFIRMED','REJECTED','CANCELLED','COMPLETED') NOT NULL DEFAULT 'PENDING',
    active_slot_key         TINYINT AS (
                                CASE
                                    WHEN status IN ('PENDING', 'CONFIRMED') THEN 1
                                    ELSE NULL
                                END
                            ) STORED,
    reason_for_visit        VARCHAR(500)    NULL,
    status_reason           VARCHAR(500)    NULL,
    cancelled_by_user_id    BIGINT UNSIGNED NULL,
    cancelled_at            TIMESTAMP       NULL,
    version                 BIGINT          NOT NULL DEFAULT 0,
    created_at              TIMESTAMP       NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at              TIMESTAMP       NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,

    CONSTRAINT pk_appointments PRIMARY KEY (id),
    CONSTRAINT uq_appointments_active_slot UNIQUE (doctor_id, appointment_date, start_time, active_slot_key),
    CONSTRAINT uq_appointments_id_patient_doctor UNIQUE (id, patient_id, doctor_id),
    CONSTRAINT chk_appointments_time_range CHECK (start_time < end_time),
    CONSTRAINT fk_appointments_patient
        FOREIGN KEY (patient_id) REFERENCES patient_profiles (id)
        ON DELETE RESTRICT ON UPDATE RESTRICT,
    CONSTRAINT fk_appointments_doctor
        FOREIGN KEY (doctor_id) REFERENCES doctor_profiles (id)
        ON DELETE RESTRICT ON UPDATE RESTRICT,
    CONSTRAINT fk_appointments_cancelled_by
        FOREIGN KEY (cancelled_by_user_id) REFERENCES users (id)
        ON DELETE SET NULL ON UPDATE RESTRICT,
    INDEX idx_appointments_doctor_date_status (doctor_id, appointment_date, status),
    INDEX idx_appointments_patient_date_status (patient_id, appointment_date, status),
    INDEX idx_appointments_status_date (status, appointment_date),
    INDEX idx_appointments_cancelled_by (cancelled_by_user_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- 6. MEDICAL_RECORDS (Consultation notes & diagnoses — composite FK attribution)
CREATE TABLE medical_records (
    id                  BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
    appointment_id      BIGINT UNSIGNED NOT NULL,
    patient_id          BIGINT UNSIGNED NOT NULL,
    doctor_id           BIGINT UNSIGNED NOT NULL,
    chief_complaint     VARCHAR(255)    NOT NULL,
    diagnosis           VARCHAR(255)    NOT NULL,
    clinical_notes      TEXT            NULL,
    treatment_plan      TEXT            NULL,
    follow_up_date      DATE            NULL,
    created_at          TIMESTAMP       NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at          TIMESTAMP       NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,

    CONSTRAINT pk_medical_records PRIMARY KEY (id),
    CONSTRAINT fk_medical_records_appointment_parties
        FOREIGN KEY (appointment_id, patient_id, doctor_id)
        REFERENCES appointments (id, patient_id, doctor_id)
        ON DELETE RESTRICT ON UPDATE RESTRICT,
    INDEX idx_med_records_patient_created (patient_id, created_at DESC),
    INDEX idx_med_records_doctor_created (doctor_id, created_at DESC),
    INDEX idx_med_records_appt_composite (appointment_id, patient_id, doctor_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- 7. PRESCRIPTIONS (Prescription header — composite FK attribution)
CREATE TABLE prescriptions (
    id                      BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
    appointment_id          BIGINT UNSIGNED NOT NULL,
    patient_id              BIGINT UNSIGNED NOT NULL,
    doctor_id               BIGINT UNSIGNED NOT NULL,
    status                  ENUM('ACTIVE','CANCELLED') NOT NULL DEFAULT 'ACTIVE',
    general_instructions    TEXT            NULL,
    issued_at               TIMESTAMP       NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_at              TIMESTAMP       NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at              TIMESTAMP       NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,

    CONSTRAINT pk_prescriptions PRIMARY KEY (id),
    CONSTRAINT fk_prescriptions_appointment_parties
        FOREIGN KEY (appointment_id, patient_id, doctor_id)
        REFERENCES appointments (id, patient_id, doctor_id)
        ON DELETE RESTRICT ON UPDATE RESTRICT,
    INDEX idx_prescriptions_patient_issued (patient_id, issued_at DESC),
    INDEX idx_prescriptions_doctor_issued (doctor_id, issued_at DESC),
    INDEX idx_prescriptions_appt_composite (appointment_id, patient_id, doctor_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- 8. PRESCRIPTION_ITEMS (Normalized medication line items)
CREATE TABLE prescription_items (
    id                  BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
    prescription_id     BIGINT UNSIGNED NOT NULL,
    medication_name     VARCHAR(150)    NOT NULL,
    dosage              VARCHAR(80)     NOT NULL,
    frequency           VARCHAR(80)     NOT NULL,
    duration            VARCHAR(80)     NOT NULL,
    instructions        VARCHAR(255)    NULL,
    created_at          TIMESTAMP       NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT pk_prescription_items PRIMARY KEY (id),
    CONSTRAINT fk_prescription_items_rx
        FOREIGN KEY (prescription_id) REFERENCES prescriptions (id)
        ON DELETE RESTRICT ON UPDATE RESTRICT,
    INDEX idx_prescription_items_rx_id (prescription_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

---

## 11. Optional Security-Hardening Extensions *(Outside Core 8-Table ERD)*

To keep the primary ERD strictly at **8 core domain tables**, the following two operational/security tables are documented as **recommended Flyway `V2__security_hardening.sql` extensions** during Sprint 14/17 (not part of the core ER diagram):

| Extension Table | Purpose | Recommended Columns | Security Note |
| :--- | :--- | :--- | :--- |
| `refresh_tokens` | Stateful revocation & rotation tracking for JWT refresh tokens (supports `POST /api/auth/logout` and reuse detection). | `id`, `user_id FK→users.id`, `token_hash CHAR(64) UNIQUE` (SHA-256), `expires_at TIMESTAMP`, `revoked_at TIMESTAMP NULL`, `replaced_by_token_id BIGINT NULL`, `created_at TIMESTAMP` | **Never** store raw refresh tokens—store only SHA-256 hashes. Alternatively, Redis may be used in cloud deployments. |
| `audit_logs` | Immutable, append-only security and compliance event log (logins, role/approval changes, PHI access events). | `id`, `actor_user_id BIGINT NULL`, `action VARCHAR(80)`, `resource_type VARCHAR(60)`, `resource_id BIGINT NULL`, `outcome ENUM('SUCCESS','DENIED','FAILURE')`, `ip_address VARCHAR(45)`, `trace_id VARCHAR(64)`, `created_at TIMESTAMP` | **Zero raw PHI** (no diagnoses, medications, or passwords) in audit rows. Retain per applicable policy. |

---

## 12. Architectural Trade-Offs Summary

| Design Choice | Alternative Considered | Why Chosen | Trade-Off Accepted |
| :--- | :--- | :--- | :--- |
| **Composite FK on `medical_records` & `prescriptions`** | Relying on `appointment_id` only + JOINs | Gives DB-guaranteed attribution **and** fast single-table patient/doctor timeline indexes (`patient_id`, `doctor_id`). | Slight extra index storage (3-column `UNIQUE KEY` on `appointments`). |
| **`STORED` generated column + `UNIQUE KEY`** | Trigger or Redis distributed lock | Pure native MySQL 8 declarative protection; zero external infra dependency. | Slightly wider `appointments` row (1 byte) + tiny insert cost. |
| **`BIGINT UNSIGNED` surrogate PKs** | `BINARY(16)` UUIDv4 / UUIDv7 | Smaller InnoDB clustered index, cleaner debugging, native Java `Long`. | Requires strict ownership checks (never trust unguessable IDs for security). |
| **MySQL `ENUM` for status columns** | Lookup tables or unconstrained `VARCHAR` | Zero extra JOINs, enforces valid values at DB level, matches Java/TS enums 1:1. | Adding a new enum state requires a Flyway `ALTER TABLE` migration. |
| **`ON DELETE RESTRICT` everywhere clinical** | `ON DELETE CASCADE` | Prevents accidental mass deletion of historical patient medical data. | Requires soft deactivation (`is_active = FALSE`) instead of hard deletes. |
| **`TIME` + `DATE` for slots, `TIMESTAMP` for audits** | Converting weekly schedules to UTC | Avoids broken recurring schedules when DST shifts occur in future regions. | Requires explicit `CLINIC_TIMEZONE` conversion when comparing to `Instant.now()`. |
| **Optional `refresh_tokens` / `audit_logs` in `V2`** | Adding to core 8-table ERD | Honors strict 8-table core domain simplicity while still planning enterprise revocation & auditability. | Must remember to add `V2` migration before claiming DB-backed refresh revocation in Sprint 14. |
