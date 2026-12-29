# VitalSync — Detailed Project Requirements & Traceability Specification

> **Companion Documents:** [README.md](../../README.md) | [database-schema.md](../architecture/database-schema.md) | [system-architecture.md](../architecture/system-architecture.md) | [api-specification.md](../api/api-specification.md) | [figma-link.md](../../design/figma-link.md) | [wireframe-specifications.md](../../design/wireframe-specifications.md)  
> **Phase:** Sprint 13 — Phase 1 (Requirements Analysis & PRD)  
> **Status:** Approved — Synced through Phase 4 (DB, API, System & UI/UX Blueprint)

---

## 1. Stakeholder & Domain Analysis

### 1.1 Business Context
Outpatient healthcare operations require high trust, strict confidentiality, and low friction between administrative scheduling and clinical care delivery. VitalSync is designed as a **single-clinic (extensible multi-specialty) outpatient EHR & appointment management system** tailored to fit cleanly into a four-sprint capstone build (Sprints 14–17) while mirroring commercial healthcare SaaS engineering standards.

### 1.2 Stakeholder Matrix
| Stakeholder | Interest | Concerns | Architectural Response |
| :--- | :--- | :--- | :--- |
| **Patients** | Fast booking, clear visit history, trustworthy prescription access. | Privacy breaches, confusing UX, double-booked appointments. | Mobile-first responsive flows, ownership-enforced APIs, atomic slot locking. |
| **Doctors** | Accurate schedule control, quick consultation documentation, safe Rx writing. | Cluttered forms, unauthorized schedule edits, missing context. | Clean weekly availability grid, appointment queue, structured `prescription_items`. |
| **Administrators** | Operational control, verified doctors, high-level KPI visibility. | Unvetted doctor accounts, unauthorized role escalation, poor auditability. | Mandatory Admin approval gate (`PENDING → APPROVED`), role-locked registration, aggregate analytics without raw PHI. |
| **Engineering Team** | Clear contracts, realistic scope, low integration friction. | Spec drift across DB/API/UI, over-engineering in Sprint 13. | Single canonical vocabulary, TypeScript + OpenAPI contract parity, ADR-documented boundaries. |
| **Reviewers / Evaluators** | Complete Sprint 13 capstone deliverables, technical rigor, honesty. | Missing diagrams, fake links, premature app code, security blind spots. | Strict documentation-only Sprint 13, explicit pending-export markers, security-first design. |

---

## 2. Core Domain Business Rules & Invariants

These rules govern **Phase 2 (Database Schema)**, **Phase 3 (API Specification & Service Logic)**, and **Phase 4 (UI/UX Flows)**.

### 2.1 Identity & Account Rules
- **BR-01 (Unique Identity):** Each email address maps to exactly one row in `users` (case-insensitive normalized lowercase email).
- **BR-02 (Least-Privilege Registration):** Public self-registration creates a `PATIENT` account by default. If a user registers through a doctor onboarding request flow, the account is created with `role = DOCTOR` and `approval_status = PENDING`. Public registration can **never** create an `ADMIN` account or an `APPROVED` doctor.
- **BR-03 (Doctor Visibility & Lifecycle Gate):** Only doctors where `users.is_active = true` **and** `doctor_profiles.approval_status = 'APPROVED'` appear in `GET /api/doctors`, accept appointments, or access clinical workflows. **`PENDING` doctors** may log in to view a restricted Pending Approval dashboard (cannot manage appointments or clinical tools). **`SUSPENDED` doctors** have `users.is_active = false` and active sessions revoked immediately.
- **BR-04 (Soft Deactivation):** User and doctor accounts are deactivated/suspended (`is_active = false` / `approval_status = 'SUSPENDED'`) rather than hard-deleted so historical medical records, prescriptions, and appointments remain referentially intact.

### 2.2 Appointment State Machine & Scheduling Rules
Allowed lifecycle statuses: `PENDING`, `CONFIRMED`, `REJECTED`, `CANCELLED`, `COMPLETED`.

| Current Status | Action / Event | Permitted Actor | Next Status | Rule / Guard |
| :--- | :--- | :--- | :--- | :--- |
| *(new)* | Book Appointment | `PATIENT` | `PENDING` | Target doctor must be `APPROVED` & active; slot must be in the future, fall within active `doctor_availability`, and have no conflicting `PENDING`/`CONFIRMED` appointment. |
| `PENDING` | Approve | `DOCTOR` (assigned) | `CONFIRMED` | Only assigned doctor may approve. |
| `PENDING` | Reject | `DOCTOR` (assigned) | `REJECTED` | Only assigned doctor may reject; optional reason recorded. |
| `PENDING` | Cancel | `PATIENT` (own), `DOCTOR` (assigned), `ADMIN` | `CANCELLED` | Optional cancellation reason; slot becomes available again. |
| `CONFIRMED` | Complete | `DOCTOR` (assigned) | `COMPLETED` | Only assigned doctor may mark consultation completed. |
| `CONFIRMED` | Cancel | `PATIENT` (own), `DOCTOR` (assigned), `ADMIN` | `CANCELLED` | Optional cancellation reason recorded. |
| `REJECTED` / `CANCELLED` / `COMPLETED` | Any transition | Any | *(Denied)* | Terminal states — returns `400 Bad Request` or `422 Unprocessable Entity`. |

- **BR-05 (Anti-Double-Booking):** Two active appointments (`PENDING` or `CONFIRMED`) cannot occupy the exact same `(doctor_id, appointment_date, start_time)` or overlap in time. Enforced using a **MySQL 8 `STORED` generated column + `UNIQUE KEY`** (`uq_appointments_active_slot`) plus a transactional `SELECT ... FOR UPDATE` row lock on `doctor_profiles` — detailed in [database-schema.md Section 6](../architecture/database-schema.md#6-concurrency-safe-anti-double-booking-design).
- **BR-06 (No Backdated Bookings):** Patients cannot create appointments in the past (server evaluates in UTC / standardized clinic timezone).

### 2.3 Clinical Record & Prescription Rules
- **BR-07 (Strict Patient Isolation / Zero IDOR):** A `PATIENT` may access profiles, appointments, medical records, and prescriptions **only** where `patient_profiles.user_id == authenticatedUserId`. Any mismatch returns `403 Forbidden` (or `404` on non-discoverable lookup).
- **BR-08 (Doctor Clinical Access Scope):** A `DOCTOR` may read a patient's historical medical records or author records/prescriptions **only** when assigned to an appointment with that patient whose status is **`CONFIRMED` or `COMPLETED`** (never unaccepted `PENDING`, `REJECTED`, or `CANCELLED` visits). See [api-specification.md](../api/api-specification.md#15-security--data-access-summary-applies-across-all-endpoints).
- **BR-09 (Appointment-Linked Prescriptions):** Every `prescriptions` row must reference a valid `doctor_id`, `patient_id`, and `appointment_id` whose doctor and patient match the prescription header, and must contain at least one `prescription_items` entry (`>= 1` medication).
- **BR-10 (Clinical Immutability Baseline):** Once issued, medical records and prescriptions are read-only to patients; editing policies after completion (addendum/amendment workflow) are deferred to P2 so MVP auditability stays clean and safe.
- **BR-11 (Admin Clinical Boundary):** Administrators manage accounts, doctor approvals, and operational appointment metrics, **not** clinical diagnoses or prescription line items by default (principle of least privilege / "minimum necessary" PHI access).

---

## 3. Detailed User Stories & Acceptance Criteria

### 3.1 Patient Stories
| ID | User Story | Priority | Acceptance Criteria (Given / When / Then) |
| :--- | :--- | :---: | :--- |
| **US-PAT-01** | As a new patient, I want to register an account so I can book consultations online. | P0 | **Given** a valid email not yet registered and a compliant password, **When** I submit `POST /api/auth/register`, **Then** a `users` row (`role=PATIENT`, BCrypt hash) and `patient_profiles` row are created and `201 Created` is returned. |
| **US-PAT-02** | As a patient, I want to search approved doctors by specialization so I can pick the right physician. | P0 | **Given** I am authenticated as a `PATIENT`, **When** I query `GET /api/doctors?specialization=Cardiology`, **Then** only `APPROVED`, active doctors matching the filter are returned (never `PENDING`/`SUSPENDED`). |
| **US-PAT-03** | As a patient, I want to book an available future time slot with a doctor. | P0 | **Given** an approved doctor has an open slot in `doctor_availability`, **When** I submit `POST /api/appointments`, **Then** an appointment with status `PENDING` is saved atomically; if another patient booked it concurrently, `409 Conflict` is returned. |
| **US-PAT-04** | As a patient, I want to cancel an upcoming appointment if my plans change. | P0 | **Given** I own a `PENDING` or `CONFIRMED` appointment, **When** I call `PATCH /api/appointments/{id}/cancel`, **Then** the status becomes `CANCELLED` with optional reason; if I target another patient's ID, `403 Forbidden` is returned. |
| **US-PAT-05** | As a patient, I want to view my medical records and prescriptions safely. | P0 | **Given** I am authenticated, **When** I call `GET /api/medical-records/my` or `GET /api/prescriptions/my`, **Then** only my own records and nested `prescription_items` are returned in reverse chronological order. |
| **US-PAT-06** | As a patient, I want to update my contact info, allergies, and emergency contact. | P0 | **Given** valid field values, **When** I submit `PUT /api/patients/me`, **Then** only mutable profile fields update (cannot modify `role`, `id`, or `email` privilege fields). |

### 3.2 Doctor Stories
| ID | User Story | Priority | Acceptance Criteria (Given / When / Then) |
| :--- | :--- | :---: | :--- |
| **US-DOC-01** | As a doctor, I want to define my weekly consultation availability so patients only book valid slots. | P0 | **Given** an authenticated `DOCTOR`, **When** I submit `PUT /api/doctors/me/availability` with valid non-overlapping time ranges (`start_time < end_time`), **Then** my schedule updates atomically and invalid ranges return `400 Bad Request`. |
| **US-DOC-02** | As a doctor, I want to approve or reject pending appointment requests assigned to me. | P0 | **Given** a `PENDING` appointment assigned to me, **When** I call `PATCH /api/appointments/{id}/status` with `CONFIRMED` or `REJECTED`, **Then** status transitions cleanly; modifying another doctor's appointment returns `403 Forbidden`. |
| **US-DOC-03** | As a doctor, I want to record consultation notes and diagnoses tied to an appointment. | P0 | **Given** an assigned appointment (`CONFIRMED` or `COMPLETED`), **When** I call `POST /api/medical-records`, **Then** a record linked to that `appointment_id`, `patient_id`, and my `doctor_id` is persisted. |
| **US-DOC-04** | As a doctor, I want to issue a structured multi-item prescription after consultation. | P0 | **Given** an assigned appointment and ≥ 1 valid medication item, **When** I call `POST /api/prescriptions`, **Then** the `prescriptions` header and all `prescription_items` save inside a single `@Transactional` boundary. |

### 3.3 Admin Stories
| ID | User Story | Priority | Acceptance Criteria (Given / When / Then) |
| :--- | :--- | :---: | :--- |
| **US-ADM-01** | As an admin, I want to list and filter all users without viewing raw clinical notes. | P0 | **Given** an authenticated `ADMIN`, **When** I call `GET /api/admin/users`, **Then** paginated user metadata (name, email, role, active flag, doctor approval status) is returned without password hashes or medical diagnoses. |
| **US-ADM-02** | As an admin, I want to approve, reject, or suspend doctor accounts. | P0 | **Given** an existing doctor profile, **When** I call `PATCH /api/admin/doctors/{id}/status`, **Then** the doctor's `approval_status` updates and non-approved doctors are immediately excluded from patient booking/search. |
| **US-ADM-03** | As an admin, I want to see high-level operational metrics on my dashboard. | P0 | **Given** an authenticated `ADMIN`, **When** I view the Admin Dashboard, **Then** aggregate counts (total patients, approved/pending doctors, appointments grouped by status) render accurately. |

---

## 4. Requirements Traceability Matrix (RTM)

| Req ID | Requirement Summary | Role(s) | Priority | Target Sprint | Primary API Endpoint(s) | Core DB Table(s) | UI Screen |
| :--- | :--- | :--- | :---: | :---: | :--- | :--- | :--- |
| `FR-AUTH-01` | Register user account | Public | P0 | S14 | `POST /api/auth/register` | `users`, `patient_profiles` / `doctor_profiles` | Login & Registration |
| `FR-AUTH-02` | Login & issue JWT + refresh | Public | P0 | S14 | `POST /api/auth/login` | `users` | Login & Registration |
| `FR-AUTH-03` | Refresh expired access token | Auth | P0 | S14 | `POST /api/auth/refresh` | `users` | Global Interceptor |
| `FR-AUTH-04` | Logout & revoke token | Auth | P0 | S14 | `POST /api/auth/logout` | `users` | App Header |
| `FR-PAT-01` | View & update own profile | `PATIENT` | P0 | S15 | `GET/PUT /api/patients/me` | `users`, `patient_profiles` | Patient Dashboard / Profile |
| `FR-PAT-02` | Browse approved doctors | Auth | P0 | S15 | `GET /api/doctors`, `GET /api/doctors/{id}` | `users`, `doctor_profiles` | Appointment Booking |
| `FR-DOC-01` | Approved-only visibility gate | All | P0 | S15 | `GET /api/doctors` | `doctor_profiles`, `users` | Appointment Booking |
| `FR-DOC-02` | Manage weekly availability | `DOCTOR` | P0 | S15 | `PUT /api/doctors/me/availability` | `doctor_availability` | Doctor Dashboard / Availability |
| `FR-APT-01` | Book appointment | `PATIENT` | P0 | S15 | `POST /api/appointments` | `appointments`, `doctor_availability` | Appointment Booking |
| `FR-APT-02` | Prevent double-booking | System | P0 | S15 | `POST /api/appointments` | `appointments` | Appointment Booking |
| `FR-APT-03` | List own/assigned appointments | `PATIENT`, `DOCTOR` | P0 | S15 | `GET /api/appointments/my` | `appointments` | Appointment Management |
| `FR-APT-04` | Approve/reject/complete appt | `DOCTOR` | P0 | S15 | `PATCH /api/appointments/{id}/status` | `appointments` | Appointment Management |
| `FR-APT-05` | Cancel appointment | `PATIENT`, `DOCTOR`, `ADMIN` | P0 | S15 | `PATCH /api/appointments/{id}/cancel` | `appointments` | Appointment Management |
| `FR-REC-01` | Create medical record | `DOCTOR` | P0 | S15 | `POST /api/medical-records` | `medical_records`, `appointments` | Medical Records |
| `FR-REC-02` | View own medical records | `PATIENT` | P0 | S15 | `GET /api/medical-records/my` | `medical_records` | Medical Records |
| `FR-REC-03` | View authorized patient records | `DOCTOR` | P0 | S15 | `GET /api/medical-records/patient/{patientId}` *(P0 helper)* | `medical_records`, `appointments` | Medical Records |
| `FR-RX-01` | Create structured prescription | `DOCTOR` | P0 | S16 | `POST /api/prescriptions` | `prescriptions`, `prescription_items` | Prescription Details |
| `FR-RX-02` | View own prescriptions | `PATIENT` | P0 | S16 | `GET /api/prescriptions/my` | `prescriptions`, `prescription_items` | Prescription Details |
| `FR-RX-03` | View authored prescriptions | `DOCTOR` | P0 | S16 | `GET /api/prescriptions/my` | `prescriptions`, `prescription_items` | Prescription Details |
| `FR-ADM-01` | List & filter all users | `ADMIN` | P0 | S15 | `GET /api/admin/users` | `users`, `doctor_profiles`, `patient_profiles` | Admin Dashboard |
| `FR-ADM-02` | Approve/reject/suspend doctor | `ADMIN` | P0 | S15 | `PATCH /api/admin/doctors/{id}/status` | `doctor_profiles`, `users` | Admin Dashboard |
| `FR-ADM-03` | Operational analytics summary | `ADMIN` | P0 | S16 | `GET /api/admin/analytics/summary` *(P0 helper)* | `users`, `doctor_profiles`, `appointments` | Admin Dashboard |
| `FR-APT-06` | Atomic appointment reschedule | `PATIENT` | P1 | S16 | `PATCH /api/appointments/{id}/reschedule` *(P1)* | `appointments`, `doctor_availability` | Appointment Management |
| `FR-RX-04` | Printable Rx view (PDF) | `PATIENT`, `DOCTOR` | P1 | S16 | Client print view | `prescriptions`, `prescription_items` | Prescription Details |

---

## 5. MVP Scope Boundaries

| In Scope (MVP — Sprints 14–17) | Explicitly Out of Scope (MVP) | Rationale |
| :--- | :--- | :--- |
| Single-clinic RBAC EHR (`PATIENT`, `DOCTOR`, `ADMIN`) | Multi-tenant hospital groups | Avoids row-level tenant isolation complexity during core build. |
| Structured weekly availability + slot booking | Live WebRTC video calling / telemedicine | Heavy infra cost (TURN/STUN/media relays) unrelated to core EHR integrity. |
| Consultation notes & diagnosis records (text) | Automated AI diagnosis / symptom triage | Clinical liability & scope bloat; violates safe MVP boundaries. |
| Multi-item structured prescriptions | Insurance claims, billing & payment gateways | Requires external payer clearinghouses & PCI-DSS scope. |
| Admin credentialing & aggregate KPI counts | Real-time BI warehouse / HL7 FHIR server | Premature enterprise complexity for a 4-sprint build. |
| JWT + BCrypt + OWASP baseline + audit metadata | Formal HIPAA/SOC 2 certification | Requires legal audit, BAAs, KMS HSM, and third-party pen-testing. |

---

## 6. Key Architectural Decisions Log (ADR Summary)

| ADR ID | Decision | Chosen Option | Rationale | Trade-Off Accepted |
| :--- | :--- | :--- | :--- | :--- |
| **ADR-001** | Frontend Language | **TypeScript (`strict: true`)** | Eliminates null/enum bugs on clinical DTOs; aligns 1:1 with Java 21 DTOs and Zod schemas. | Slightly higher initial setup effort for types. |
| **ADR-002** | Backend Architecture | **Spring Boot 3 Modular Monolith** | Package-by-feature (`auth`, `patient`, `doctor`, `appointment`, `medicalrecord`, `prescription`, `admin`) gives clean boundaries without microservice network overhead. | Horizontal scaling happens per full service instance rather than per module. |
| **ADR-003** | Database Strategy | **MySQL 8 (8 normalized tables + Flyway)** | Strict ACID transactions & FK integrity; Flyway keeps schema migrations reproducible across dev/CI/AWS RDS. | Requires careful migration scripts on schema changes. |
| **ADR-004** | Token Storage Strategy | **In-memory Access JWT + `HttpOnly` Refresh Cookie** | Protects refresh credentials from XSS theft while preserving stateless API verification. | Requires CSRF-safe `SameSite=Strict` + CORS credential config. |
| **ADR-005** | Clinical Authorization | **RBAC + Ownership Check + Admin PHI Boundary** | Satisfies least-privilege: prevents IDOR across patients and keeps Admin focused on operations rather than raw medical notes. | Slight extra query/service check per clinical request. |

---

## 7. Assumptions, Risks & Mitigations

### Key Assumptions
1. Audit/event instants (`created_at`, `updated_at`, `issued_at`, `cancelled_at`, `status_updated_at`) are stored in **UTC** as MySQL `TIMESTAMP`. Recurring weekly schedules (`doctor_availability`) and booked consultation slots (`appointments.appointment_date`, `start_time`, `end_time`) are stored in the clinic's local timezone and converted via `CLINIC_TIMEZONE` when checking future instants. See [database-schema.md](../architecture/database-schema.md#8-utc-storage--clinic-timezone-handling).
2. Seeded demo accounts (1 Admin, sample Doctors, sample Patients) will be loaded in Sprint 14 via a repeatable dev-only script—never hardcoded production credentials.
3. Initial deployment targets a single outpatient clinic timezone (`Asia/Kolkata` or configurable clinic timezone).

### Risks & Mitigations
| Risk | Severity | Likelihood | Mitigation Strategy |
| :--- | :---: | :---: | :--- |
| **Concurrent double-booking race condition** | High | Medium | Wrap `POST /api/appointments` in `@Transactional`, validate inside row lock on `doctor_profiles`, and enforce DB-level conflict protection. |
| **IDOR / Cross-patient data leakage** | Critical | Low–Medium | Extract `userId` strictly from SecurityContext JWT (never trust client-sent `patientId` on `/my` routes); write negative security tests in Sprint 17. |
| **Scope creep in Sprints 14–16** | High | High | Freeze P0 backlog strictly at Sprint 13 approval; defer all P2 items (video, AI, billing) to Future Scope. |
| **Unapproved doctors appearing in search** | High | Low | Enforce `approval_status = 'APPROVED' AND is_active = true` at the repository query layer—not solely in frontend filters. |
| **Credential exposure in Git** | Critical | Medium | Use `.env` / AWS Secrets Manager, commit `.env.example` only, enforce `.gitignore` rules, and add secret scanning in CI. |
| **Regulatory misunderstanding** | Medium | Medium | Label VitalSync explicitly as a **capstone planning prototype**, not a certified production EHR, across all documentation and UI footers. |

---

## 8. Privacy & Regulatory Compliance Considerations

Although VitalSync is a **planning blueprint and capstone prototype** (not certified for real Protected Health Information), an eventual production deployment would need to satisfy applicable healthcare privacy regulations such as **HIPAA** (United States), **GDPR** (EU), or the **DPDP Act** (India). Key architectural touchpoints planned in advance:

- **Encryption in Transit & at Rest:** TLS 1.2+ on all client/API/DB links; AWS RDS AES-256 encryption at rest in production.
- **Data Minimization:** Collect only clinically or operationally necessary fields; exclude clinical text from Admin user directory APIs.
- **Auditability:** Track actor, action, resource ID, timestamp, and outcome for logins, role changes, approvals, record accesses, and prescription issuance (without logging raw clinical content).
- **Retention & Consent:** Soft deletion protects clinical audit trails; production deployments require explicit patient consent flows, data-retention schedules, breach-notification procedures, and formal Business Associate Agreements (BAAs) with cloud vendors.
