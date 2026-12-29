# VitalSync — Enterprise Healthcare Management & EHR System

> **Prodesk IT — Sprint 13 Capstone Blueprint (Planning, Architecture & Design Phase)**  
> **Repository:** `prodesk-capstone-VitalSync`  
> **Status:** ✅ Phase 5 Documentation Complete — Final Blueprint & Audit Ready *(Manual Figma, PNG exports, GitHub push & demo video pending)*  
> **Prototype Notice:** *VitalSync is an architectural blueprint and academic/capstone planning prototype. It is **not** a certified, production-ready, HIPAA/GDPR/DPDP-audited Electronic Health Record (EHR) system.*

---

## Table of Contents

1. [Project Title and Introduction](#1-project-title-and-introduction)
2. [Problem Statement](#2-problem-statement)
3. [Proposed Solution](#3-proposed-solution)
4. [Project Vision and Objectives](#4-project-vision-and-objectives)
5. [Target Users](#5-target-users)
6. [User Roles and Permissions (RBAC)](#6-user-roles-and-permissions-rbac)
7. [Functional Requirements](#7-functional-requirements)
8. [Non-Functional Requirements](#8-non-functional-requirements)
9. [Complete Technology Stack](#9-complete-technology-stack)
10. [Core Features Categorized by Priority (P0 / P1 / P2)](#10-core-features-categorized-by-priority-p0--p1--p2)
11. [User Journeys](#11-user-journeys)
12. [Application Routing Structure](#12-application-routing-structure)
13. [API Architecture Overview](#13-api-architecture-overview)
14. [Database Architecture Overview](#14-database-architecture-overview)
15. [Security Considerations](#15-security-considerations)
16. [Error Handling Strategy](#16-error-handling-strategy)
17. [Responsive Design Requirements](#17-responsive-design-requirements)
18. [Future Scope](#18-future-scope)
19. [Development Roadmap (Sprints 14–17)](#19-development-roadmap-sprints-1417)
20. [Figma Design Link](#20-figma-design-link)
21. [Architecture Diagram Links](#21-architecture-diagram-links)
22. [Repository Structure & Phase Tracker](#22-repository-structure--phase-tracker)

---

## 1. Project Title and Introduction

**VitalSync** is a centralized, role-based **Enterprise Healthcare Management and Electronic Health Record (EHR) System** designed to unify outpatient clinical workflows across **Patients**, **Doctors**, and **Administrators**.

This repository serves as the **Sprint 13 Capstone architectural blueprint** produced before writing a single line of functional application code. It establishes:

- A validated Product Requirements Document (PRD) and requirements traceability matrix.
- A normalized MySQL 8 database schema and Entity-Relationship Diagram (ERD).
- A contract-first REST API specification with role-level security definitions.
- System, workflow, and security architecture documentation.
- Responsive UI/UX specifications and Figma wireframe instructions across Desktop, Tablet, and Mobile viewports.
- A realistic 4-sprint implementation roadmap (Sprints 14–17).

---

## 2. Problem Statement

Small-to-midsize clinics and multi-specialty outpatient practices frequently rely on disconnected spreadsheets, phone bookings, paper intake forms, and unencrypted messaging tools to coordinate patient care. This fragmentation causes:

- **Appointment Friction & Scheduling Conflicts:** Double bookings, missed confirmations, and no real-time visibility into physician availability.
- **Siloed Clinical Records:** Consultation notes and historical diagnoses are difficult for authorized doctors to review and inaccessible to patients who need continuity of care.
- **Prescription Error Risk:** Handwritten or loosely formatted prescriptions lack structured dosage, frequency, duration, and audit traceability.
- **Weak Access Governance:** Without Role-Based Access Control (RBAC) and resource-level authorization, clinics face high risk of unauthorized exposure of Protected Health Information (PHI).
- **Lack of Operational Visibility:** Administrators lack centralized dashboards to verify physician credentials, deactivate accounts, monitor booking volume, and track platform health.

---

## 3. Proposed Solution

**VitalSync** solves these problems through a single, secure, layered web platform composed of:

1. **A Role-Aware React + TypeScript Frontend** built with Tailwind CSS and Shadcn UI, providing tailored dashboards and responsive workflows for Patients, Doctors, and Administrators.
2. **A Spring Boot 3 (Java 21) REST API Backend** structured around strict separation of concerns (`Controller → Service → Repository`), secured by Spring Security, BCrypt password hashing, JWT access/refresh authentication, and method-level RBAC with ownership checks.
3. **A Normalized MySQL 8 Relational Database** (8 core domain tables) enforcing referential integrity across user accounts, clinical profiles, availability schedules, appointments, medical records, and structured prescriptions.
4. **Operational Governance & Auditability** enabling administrators to approve or suspend doctor accounts, oversee platform activity, and review operational metrics without compromising patient confidentiality.

---

## 4. Project Vision and Objectives

### Vision
To deliver a clean, reliable, and security-first healthcare coordination platform that simplifies outpatient scheduling, clinical documentation, and prescription management—while serving as an exemplary blueprint for commercial-grade full-stack engineering.

### Measurable Objectives
| ID | Objective | Success Indicator (Target by Sprint 17) |
| :--- | :--- | :--- |
| **OBJ-1** | Streamline patient appointment booking | End-to-end booking flow completable in ≤ 4 steps with zero double-bookings under concurrent requests. |
| **OBJ-2** | Enforce strict data privacy & RBAC | 100% of protected endpoints verify JWT + role; 0% cross-patient data leakage in security tests (IDOR prevention). |
| **OBJ-3** | Digitize consultation & prescription records | Structured medical records and multi-item prescriptions linked to verified appointments and authoring doctors. |
| **OBJ-4** | Ensure administrative governance | Admins can approve/reject/suspend doctor accounts before those doctors appear in patient search results. |
| **OBJ-5** | Achieve production-grade engineering hygiene | OpenAPI docs, automated unit/integration tests, Dockerized deployment, and CI/CD pipeline via GitHub Actions. |
| **OBJ-6** | Deliver accessible, responsive UX | WCAG 2.1 AA contrast compliance and responsive layouts across Desktop, Tablet, and Mobile viewports. |

---

## 5. Target Users

| Persona | Profile | Primary Pain Points | Key Needs in VitalSync |
| :--- | :--- | :--- | :--- |
| **Patient** | Adults and caregivers managing routine or follow-up outpatient care. | Calling clinics to check slots, losing paper prescriptions, no visibility into visit history. | Fast doctor discovery, self-service booking/rescheduling/cancellation, secure access to records and prescriptions. |
| **Doctor** | Licensed outpatient physicians managing daily consultation queues. | Disorganized schedules, missing patient context before visits, repetitive prescription writing. | Control over weekly availability, appointment approval queue, authorized patient history view, structured e-prescriptions. |
| **Clinic Administrator** | Operations managers overseeing staffing, compliance, and scheduling. | Onboarding/verifying doctors manually, no unified view of user status or clinic activity. | Doctor approval workflow, user lifecycle & role management, appointment oversight, high-level operational analytics. |

---

## 6. User Roles and Permissions (RBAC)

VitalSync enforces **strict Role-Based Access Control (RBAC)** combined with **resource-level ownership validation**. Every authenticated request resolves both the caller's role (`PATIENT`, `DOCTOR`, `ADMIN`) and identity (`userId`) from the verified JWT.

> **Core Security Invariant:** A `PATIENT` can **never** read, create, update, or infer another patient's profile, appointments, medical records, or prescriptions. A `DOCTOR` can access a patient's medical information **only** when authorized through an assigned clinical relationship (active/historical appointment).

| Capability / Resource | Unauthenticated | `PATIENT` | `DOCTOR` | `ADMIN` |
| :--- | :---: | :---: | :---: | :---: |
| Register patient account / Login / Refresh / Logout | ✅ (Auth routes) | ✅ | ✅ | ✅ |
| Search & view **approved** doctor directory & profiles | ❌ (or public summary P1)* | ✅ | ✅ | ✅ |
| View & update own patient profile | ❌ | ✅ (Own only) | ❌ | ❌ |
| Manage own availability schedule | ❌ | ❌ | ✅ (Own only) | ❌ |
| Book an appointment | ❌ | ✅ (Self only) | ❌ | ❌ |
| View appointments | ❌ | ✅ (Own only) | ✅ (Assigned only) | ✅ (All — operational view) |
| Approve or reject appointment requests | ❌ | ❌ | ✅ (Assigned only) | ❌ |
| Cancel appointment | ❌ | ✅ (Own, before completion) | ✅ (Assigned, with reason) | ✅ (Policy override) |
| Reschedule appointment | ❌ | ✅ (Own, future slots) | ❌ | ❌ |
| View medical records | ❌ | ✅ (Own only) | ✅ (Authorized patients only) | ❌ (No clinical PHI access by default) |
| Create medical records / consultation notes | ❌ | ❌ | ✅ (Assigned appointment) | ❌ |
| View prescriptions | ❌ | ✅ (Own only) | ✅ (Authored only) | ❌ (No clinical PHI access by default) |
| Create prescriptions & prescription items | ❌ | ❌ | ✅ (Authored, linked to appt) | ❌ |
| View all user accounts & metadata | ❌ | ❌ | ❌ | ✅ |
| Approve / reject / suspend doctor accounts | ❌ | ❌ | ❌ | ✅ |
| Manage user roles / account active status | ❌ | ❌ | ❌ | ✅ |
| View operational analytics (aggregate counts) | ❌ | ❌ | ❌ | ✅ |

*\*In the MVP (P0), `GET /api/doctors` and `GET /api/doctors/{id}` require authentication to minimize directory scraping; public catalog access can be considered in P1 with rate limiting.*

---

## 7. Functional Requirements

Detailed user stories, acceptance criteria (Given/When/Then), business rules, and full traceability are documented in [docs/requirements/project-requirements.md](docs/requirements/project-requirements.md).

### 7.1 Authentication & Account Lifecycle (`AUTH`)
- **FR-AUTH-01:** Users can register as a `PATIENT` (default role; self-registration never grants `ADMIN` or pre-approved `DOCTOR`). Doctor onboarding requests create a `DOCTOR` account with `PENDING` approval status requiring Admin approval.
- **FR-AUTH-02:** Registered active users can authenticate via email and password to receive a short-lived JWT Access Token and a rotated Refresh Token.
- **FR-AUTH-03:** Expired access tokens can be renewed via the refresh endpoint without forcing re-login until refresh expiry or revocation.
- **FR-AUTH-04:** Logging out invalidates the active session/refresh token and clears client-side auth state.

### 7.2 Patient Management (`PAT`)
- **FR-PAT-01:** Authenticated patients can retrieve and update their own demographic, contact, emergency contact, and baseline health metadata (e.g., blood group, allergies).
- **FR-PAT-02:** Patients can browse and filter `APPROVED` doctors by specialization, name, or clinic availability.

### 7.3 Doctor Management & Availability (`DOC`)
- **FR-DOC-01:** Only doctors with `approval_status = APPROVED` and active user accounts appear in patient doctor search results and can receive bookings.
- **FR-DOC-02:** Doctors can configure, add, update, or disable recurring weekly availability windows (day of week, start time, end time, slot duration).
- **FR-DOC-03:** Doctors can view their dashboard KPIs (pending requests, today's appointments, completed consultations).

### 7.4 Appointment Lifecycle (`APT`)
- **FR-APT-01:** Patients can book an appointment with an `APPROVED` doctor within an active availability slot for a future date/time.
- **FR-APT-02:** The system prevents double-booking of the same doctor and overlapping time slot atomically using database constraints and transactional validation.
- **FR-APT-03:** Patients and doctors can view their own/assigned appointments with filtering by status and date range.
- **FR-APT-04:** Doctors can transition `PENDING` appointments to `CONFIRMED` or `REJECTED`, and `CONFIRMED` appointments to `COMPLETED`.
- **FR-APT-05:** Patients (for own appointments) and doctors (for assigned appointments) can `CANCEL` eligible appointments with an optional reason.
- **FR-APT-06:** Patients can reschedule eligible future appointments to another open slot of the same doctor (P1 workflow; MVP supports cancel + rebook if needed, or atomic reschedule endpoint).

### 7.5 Medical Records (`REC`)
- **FR-REC-01:** Doctors can create consultation notes and medical records (chief complaint, diagnosis, observations, treatment notes) associated with an assigned patient and appointment.
- **FR-REC-02:** Patients can view their own chronological medical record history in read-only mode.
- **FR-REC-03:** Doctors can view medical records for patients with whom they have an authorized appointment relationship.

### 7.6 Prescriptions (`RX`)
- **FR-RX-01:** Doctors can issue a structured prescription linked to a specific doctor, patient, and consultation/appointment, containing one or more medication line items (`prescription_items`: medicine name, dosage, frequency, duration, instructions).
- **FR-RX-02:** Patients can view their own prescriptions and detailed line items in read-only mode.
- **FR-RX-03:** Doctors can view prescriptions they have authored and filter by patient or appointment.

### 7.7 Administration & Governance (`ADM`)
- **FR-ADM-01:** Admins can list, search, and filter all platform users (doctors and patients) without exposing sensitive clinical diagnoses or password hashes.
- **FR-ADM-02:** Admins can approve, reject, or suspend/deactivate doctor accounts (`PENDING → APPROVED`, `REJECTED`, or `SUSPENDED`) and toggle active status for user accounts.
- **FR-ADM-03:** Admins can view aggregate operational analytics (total patients, approved/pending doctors, appointment counts by status).
- **FR-ADM-04:** Admins can monitor platform activity summaries and appointment operations across the clinic.

---

## 8. Non-Functional Requirements

| Category | Requirement | Target / Standard |
| :--- | :--- | :--- |
| **Security & Privacy** | Passwords hashed with BCrypt (cost factor ≥ 10–12); stateless JWT access tokens + secure refresh tokens; HTTPS/TLS 1.2+ in transit; strict RBAC + ownership checks; zero PHI in logs. | OWASP Top 10 & ASVS Level 2 baseline guidance |
| **Performance** | Paginated API list endpoints (`page`, `size`, `sort`); indexed foreign keys and query filters; responsive UI rendering. | p95 API latency < 300 ms (standard reads), < 500 ms (writes) under capstone load |
| **Reliability & Integrity** | ACID transactions (`@Transactional`) for booking, status transitions, and multi-item prescription creation; optimistic/pessimistic locking or unique composite index against double-booking. | Zero orphan records; zero duplicate booked slots |
| **Availability** | Health check endpoints via Spring Boot Actuator (`/actuator/health`); containerized restart policies in Docker/AWS. | Design target: 99.5% uptime for pilot deployments |
| **Accessibility** | Semantic HTML, ARIA labels via Radix/Shadcn UI primitives, keyboard navigation, color contrast ≥ 4.5:1 (normal text) and ≥ 3:1 (large text/UI). | WCAG 2.1 Level AA |
| **Responsiveness** | Fluid grids, responsive navigation (sidebar → drawer/bottom bar), horizontal table scroll or card fallback on small screens. | Desktop (`≥1280px`), Tablet (`768px–1279px`), Mobile (`≤767px`) |
| **Maintainability** | Modular layered architecture, strict DTO separation (never expose JPA entities directly), OpenAPI 3 specification, TypeScript strict mode, linting & formatting. | ≥ 70% service-layer unit test coverage target in Sprint 17 |
| **Scalability** | Stateless backend API enabling horizontal scaling behind a load balancer; externalized configuration via environment variables; MySQL read-index optimization. | Supports multi-instance Spring Boot deployment |
| **Compliance Framing** | Architectural awareness of HIPAA (US) and DPDP Act (India) principles: data minimization, encryption, audit trails, least privilege. | Planning prototype — **not** certified for live patient data |

---

## 9. Complete Technology Stack

### 9.1 Proposed Stack & Architecture Verification

| Layer | Technology | Role in VitalSync | Justification |
| :--- | :--- | :--- | :--- |
| **Frontend Build** | React 18+ with Vite | SPA framework & fast dev/build bundler | Rapid HMR, clean ES module builds, strong ecosystem for enterprise dashboards. |
| **Frontend Language** | **TypeScript** *(Recommended over JS)* | Static typing across UI, Redux, API DTOs & Zod schemas | **See justification below.** |
| **Styling & UI Kit** | Tailwind CSS + Shadcn UI | Design system & accessible primitives | Built on Radix UI (WCAG keyboard/ARIA compliance), full code ownership, consistent spacing/tokens for healthcare SaaS. |
| **Routing** | React Router v6 | Client-side routing & role-based route guards | Declarative nested layouts per role (`PatientLayout`, `DoctorLayout`, `AdminLayout`). |
| **State Management** | Redux Toolkit (+ RTK slices) | Global auth session, user context, UI filters & async state | Predictable centralized state, DevTools traceability, clean separation from local form state. |
| **HTTP Client** | Axios | REST client with request/response interceptors | Cleanly attaches Bearer JWT, handles `401` token refresh queuing, and normalizes API errors. |
| **Forms & Validation** | React Hook Form + Zod | Performant forms & schema-driven client validation | Minimal re-renders; Zod schemas mirror backend Jakarta Bean Validation rules for consistent UX. |
| **Icons** | Lucide Icons | Clean, uniform stroke iconography | Lightweight, tree-shakeable, cohesive modern healthcare SaaS aesthetic. |
| **Backend Runtime** | Java 21 (LTS) | Enterprise JVM runtime | Long-term support, records for immutable DTOs, pattern matching, strong type safety. |
| **Backend Framework** | Spring Boot 3.x | Layered REST API framework | Industry-standard DI, auto-configuration, Actuator monitoring, production maturity. |
| **Security** | Spring Security 6 + JWT (`jjwt` / Nimbus) | Authentication, authorization & filter chain | Stateless RBAC, method-level `@PreAuthorize`, BCryptPasswordEncoder, CORS/CSP controls. |
| **Persistence** | Spring Data JPA + Hibernate | ORM, repositories & transaction management | Rapid CRUD productivity, JPQL/Specification filtering, clean entity mapping & `@Transactional` boundaries. |
| **Build Tool** | Maven | Backend dependency & build lifecycle | Standard CI/CD compatibility, reproducible builds in Docker multi-stage pipelines. |
| **Database** | MySQL 8.x | Normalized relational database (8 core tables) | ACID guarantees, InnoDB row locking, composite indexing, UTF8MB4 support, wide AWS RDS support. |
| **API Docs** | Swagger / OpenAPI 3 (`springdoc-openapi`) | Living REST contract documentation | Auto-generated interactive API explorer aligned directly with Spring controllers & DTOs. |
| **Testing & QA** | Postman (+ JUnit 5/Mockito/Testcontainers planned) | API verification & automated testing | Collection-based regression tests during Sprints 14–17. |
| **Diagramming** | Mermaid (in Markdown) / Draw.io / dbdiagram.io | Version-controlled ER & architecture diagrams | Git-diffable source exported to PNG/SVG for Sprint 13 submission. |
| **Design Tool** | Figma | High-fidelity UI mockups & responsive wireframes | Standard design-to-dev handoff across Desktop, Tablet, and Mobile viewports. |
| **Source Control** | Git & GitHub | Version control, PR reviews & collaboration | Branch protection, traceable commits, integrated GitHub Actions CI/CD. |
| **Deployment Plan** | Docker + AWS + GitHub Actions | Containerization, cloud hosting & CI/CD | Reproducible environments; planned AWS architecture (ECS/EC2 + RDS MySQL + S3/CloudFront + Secrets Manager). |

### 9.2 Key Technology Recommendation: **TypeScript vs JavaScript**

> **Recommendation: Use TypeScript (`strict: true`) instead of plain JavaScript.**

**Architectural Justification:**
1. **Healthcare Data Safety:** EHR payloads contain strictly structured enums (`UserRole`, `AppointmentStatus`, `DoctorApprovalStatus`) and nullable clinical fields (e.g., `allergies`, `notes`, `cancelledReason`). TypeScript eliminates whole classes of `undefined` dereferencing and invalid enum typos at compile time.
2. **Contract Parity with Java 21 / Spring Boot 3:** Because the backend uses strongly typed Java records/DTOs, TypeScript interfaces mirror the OpenAPI specification 1:1, minimizing frontend-backend integration bugs across Sprints 14–17.
3. **Synergy with React Hook Form & Zod:** `z.infer<typeof schema>` generates static types directly from validation schemas with zero duplicate definitions.
4. **Enterprise Readiness:** Commercial healthcare SaaS teams expect TypeScript for safer refactoring, IDE autocomplete, and onboarding maintainability.

### 9.3 Approved Supporting Additions (No Core Stack Replacements)
No core technology from the requested stack is replaced. The following lightweight supporting tools are **approved** for Sprint 14 initialization:
- **Flyway** *(Database Migration Tool)*: Version-controls MySQL DDL changes (`V1__init_schema.sql`) instead of relying on Hibernate `ddl-auto=update`.
- **springdoc-openapi-starter-webmvc-ui**: Implements Swagger/OpenAPI 3 directly inside Spring Boot 3.

---

## 10. Core Features Categorized by Priority (P0 / P1 / P2)

Scope is intentionally disciplined to be **realistic for a 4-sprint MVP** (Sprints 14–17).

### P0 — Must-Have MVP (Sprints 14–16 Core)
- User registration (`PATIENT` self-signup), secure login, JWT access + refresh token rotation, and logout.
- BCrypt password hashing and RBAC (`PATIENT`, `DOCTOR`, `ADMIN`) with strict ownership checks.
- Role-specific dashboards with key summary cards (`Patient`, `Doctor`, `Admin`).
- Patient profile view & update (`GET/PUT /api/patients/me`).
- Doctor directory search & detail view (`APPROVED` doctors only).
- Doctor weekly availability management (`PUT /api/doctors/me/availability`).
- Appointment booking with double-booking prevention and full status lifecycle (`PENDING`, `CONFIRMED`, `REJECTED`, `CANCELLED`, `COMPLETED`).
- Medical records creation by doctors and read-only viewing by authorized doctors & owning patient.
- Structured multi-item prescriptions (`prescriptions` + `prescription_items`) linked to appointments.
- Admin user directory listing and doctor account approval / suspension workflow (`PATCH /api/admin/doctors/{id}/status`).
- Admin operational analytics summary (user counts, pending approvals, appointment totals by status).
- Standardized error handling, Zod + Bean Validation, and OpenAPI/Swagger documentation.

### P1 — Important Enhancements (Sprint 16 Stretch / Early Post-MVP)
- Dedicated appointment rescheduling workflow with slot-swap validation (atomic cancel + rebook transaction).
- Server-side pagination, sorting, and multi-facet filtering across doctor search, appointments, and admin user lists.
- Printable / PDF-exportable prescription view (client-side print stylesheet).
- In-app notification banner / email notification stubs (appointment confirmation & cancellation alerts).
- Persistent audit log viewer for Admin security/activity monitoring (metadata only, no raw PHI).
- Rate limiting on authentication endpoints (`/api/auth/*`) to mitigate brute-force attacks.
- Doctor self-onboarding application form with license number and bio fields.

### P2 — Future Enhancements (Explicitly Out of Scope for MVP)
- Multi-clinic / multi-tenant organization support.
- Lab results ingestion & diagnostic imaging file attachments (encrypted S3 storage + presigned URLs).
- Two-factor authentication (TOTP / SMS MFA) and SSO (SAML 2.0 / OIDC).
- Patient-doctor secure asynchronous messaging.
- Automated reminders (SMS / WhatsApp / Email via AWS SES/SNS).
- External interoperability (HL7 FHIR R4 / ICD-10 coding catalog).

### Explicitly Excluded from MVP (Out-of-Scope Guardrails)
To keep Sprints 14–17 achievable and high quality, the following are **excluded** from the MVP:
- ❌ **Live Video Calling / Telemedicine WebRTC** (high infra & TURN/STUN complexity).
- ❌ **Complex AI Diagnosis / Symptom Checker** (clinical safety, hallucination, and regulatory risk; optional non-clinical AI helper may only be evaluated in Sprint 16 *after* all P0 items pass QA).
- ❌ **Insurance Claims, Billing & Payment Gateway Integrations** (PCI/payer clearinghouse complexity outside core EHR scope).

---

## 11. User Journeys

### Journey 1: Patient — Discover, Book & View Prescription
1. Patient visits `/register`, submits validated registration details, and receives a `PATIENT` account.
2. Patient logs in via `/login`, lands on `/patient/dashboard`, and completes personal/emergency contact info under `/patient/profile`.
3. Patient searches `/patient/doctors` (filtered by specialization), opens a doctor's profile, views available time slots, and submits an appointment booking (`PENDING`).
4. Once the doctor approves (`CONFIRMED`), the patient sees the updated status under `/patient/appointments`.
5. After the consultation is marked `COMPLETED`, the patient opens `/patient/medical-records` to review consultation notes and `/patient/prescriptions/:id` to view structured medication instructions.

### Journey 2: Doctor — Availability, Consultation & e-Prescription
1. Doctor logs in (account previously `APPROVED` by Admin) and lands on `/doctor/dashboard`.
2. Doctor navigates to `/doctor/availability` and defines weekly consultation windows and slot durations.
3. Doctor reviews incoming `PENDING` appointment requests on `/doctor/appointments`, approves (`CONFIRMED`) or rejects (`REJECTED`) requests.
4. During/after consultation with an assigned patient, the doctor opens the patient's authorized medical history, logs a new medical record (diagnosis & clinical notes), creates a structured multi-item prescription linked to that appointment, and marks the appointment `COMPLETED`.

### Journey 3: Admin — Credentialing & Operational Oversight
1. Admin logs in via `/login` and lands on `/admin/dashboard`.
2. Admin inspects operational KPIs (total patients, active doctors, pending doctor approvals, appointments by status).
3. Admin opens `/admin/users` (filtered to pending doctors), reviews the doctor's credentials/specialization, and approves or rejects the account via status update.
4. If a doctor leaves the clinic or violates policy, Admin suspends/deactivates the account so it immediately disappears from patient search and blocks new logins/bookings.

---

## 12. Application Routing Structure

All private routes are wrapped by a `<ProtectedRoute allowedRoles={[...]} />` guard redirecting unauthenticated users to `/login` and unauthorized roles to `/unauthorized` (403).

```text
Public Routes
├── /                          → Redirects to /login (or role dashboard if authenticated)
├── /login                     → Login Screen (All roles)
├── /register                  → Patient Registration Screen (+ Doctor application note)
└── /unauthorized              → 403 Access Denied Page

Patient Routes (Role: PATIENT | Layout: PatientLayout)
├── /patient/dashboard         → Patient Overview Dashboard
├── /patient/doctors           → Doctor Directory & Search
├── /patient/doctors/:id/book  → Doctor Profile & Appointment Booking
├── /patient/appointments      → Appointment Management (Upcoming, History, Cancel)
├── /patient/medical-records   → Own Medical Records (Read-only timeline)
├── /patient/prescriptions     → Own Prescriptions List
├── /patient/prescriptions/:id → Prescription Details View
└── /patient/profile           → Personal Profile & Emergency Contact Form

Doctor Routes (Role: DOCTOR | Layout: DoctorLayout)
├── /doctor/dashboard          → Doctor Overview Dashboard
├── /doctor/availability       → Weekly Schedule & Slot Configuration
├── /doctor/appointments       → Assigned Appointments (Approve/Reject/Complete/Cancel)
├── /doctor/patients/:patientId/records → Authorized Patient Medical History & New Note
├── /doctor/prescriptions      → Authored Prescriptions List
├── /doctor/prescriptions/new  → Create Prescription (linked to appointment)
├── /doctor/prescriptions/:id  → Prescription Details View
└── /doctor/profile            → Doctor Profile & Credentials

Admin Routes (Role: ADMIN | Layout: AdminLayout)
├── /admin/dashboard           → Operational Analytics Dashboard
├── /admin/users               → User Directory (Patients & Doctors)
├── /admin/doctors             → Doctor Approval & Status Management Queue
└── /admin/appointments        → Platform-Wide Appointment Oversight (Read/Cancel)

Fallback Route
└── *                          → 404 Not Found Page
```

---

## 13. API Architecture Overview

The backend exposes a stateless RESTful JSON API under the `/api` prefix following resource-oriented conventions, consistent HTTP status codes, and OpenAPI 3 documentation. The complete contract (all 19 core endpoints, request/response payloads, validation rules, RBAC/ownership checks, error envelope, and supporting RTM read endpoints) is documented in [docs/api/api-specification.md](docs/api/api-specification.md).

| Module | Method & Endpoint | Purpose | Required Role |
| :--- | :--- | :--- | :--- |
| **Auth** | `POST /api/auth/register` | Register new user account (`PATIENT` default; `DOCTOR` pending approval) | Public |
| **Auth** | `POST /api/auth/login` | Authenticate credentials and issue JWT access + refresh token | Public |
| **Auth** | `POST /api/auth/refresh` | Exchange valid refresh token for new access token | Public (Valid Refresh Token) |
| **Auth** | `POST /api/auth/logout` | Revoke active refresh token and end session | Authenticated |
| **Patients** | `GET /api/patients/me` | Get authenticated patient's profile | `PATIENT` |
| **Patients** | `PUT /api/patients/me` | Update authenticated patient's profile | `PATIENT` |
| **Doctors** | `GET /api/doctors` | Search/list `APPROVED` doctors (paginated, filterable) | Authenticated |
| **Doctors** | `GET /api/doctors/{id}` | Retrieve doctor profile details & availability summary | Authenticated |
| **Doctors** | `PUT /api/doctors/me/availability` | Replace/update doctor's weekly availability schedule | `DOCTOR` |
| **Appointments** | `POST /api/appointments` | Book an appointment slot with an approved doctor | `PATIENT` |
| **Appointments** | `GET /api/appointments/my` | List caller's own (patient) or assigned (doctor) appointments | `PATIENT`, `DOCTOR` |
| **Appointments** | `PATCH /api/appointments/{id}/status` | Update appointment status (`CONFIRMED`, `REJECTED`, `COMPLETED`) | `DOCTOR` (Assigned) |
| **Appointments** | `PATCH /api/appointments/{id}/cancel` | Cancel an eligible appointment with optional reason | `PATIENT` (Own), `DOCTOR` (Assigned), `ADMIN` |
| **Medical Records** | `GET /api/medical-records/my` | View own medical record history | `PATIENT` |
| **Medical Records** | `POST /api/medical-records` | Create consultation note / medical record for an appointment | `DOCTOR` (Assigned) |
| **Prescriptions** | `GET /api/prescriptions/my` | View own prescriptions (patient) or authored prescriptions (doctor) | `PATIENT`, `DOCTOR` |
| **Prescriptions** | `POST /api/prescriptions` | Create structured prescription with line items for an appointment | `DOCTOR` (Assigned) |
| **Admin** | `GET /api/admin/users` | List and filter all platform users (no clinical PHI) | `ADMIN` |
| **Admin** | `PATCH /api/admin/doctors/{id}/status` | Approve, reject, or suspend a doctor account | `ADMIN` |

> **Supporting Read/Operational Endpoints** (e.g., `GET /api/doctors/{id}/availability`, `GET /api/medical-records/patient/{patientId}`, `GET /api/prescriptions/{id}`, `GET /api/admin/analytics/summary`, `GET /api/admin/appointments`) are separated cleanly in [api-specification.md Appendix A](docs/api/api-specification.md#appendix-a--supporting-read-endpoints-referenced-in-rtm-non-core).

---

## 14. Database Architecture Overview

VitalSync uses a **normalized MySQL 8 (InnoDB, `utf8mb4`)** relational schema with **exactly 8 core domain tables** designed to eliminate duplicate identity data and enforce strict clinical linkage. The complete column-level dictionary, constraints, indexing strategy, anti-double-booking design, reference DDL, and export-ready Mermaid ER diagram are documented in [docs/architecture/database-schema.md](docs/architecture/database-schema.md).

| # | Table Name | Responsibility | Primary Key / Key Relationships |
| :---: | :--- | :--- | :--- |
| 1 | `users` | Centralized authentication, role (`PATIENT`, `DOCTOR`, `ADMIN`), email, BCrypt password hash, active status. | `PK: id` (Single source of truth for identity) |
| 2 | `patient_profiles` | Patient-specific demographics, DOB, blood group, allergies, emergency contact. | `PK: id`, `FK/UNIQUE: user_id → users.id` (1:1) |
| 3 | `doctor_profiles` | Specialization, license number, years of experience, consultation fee, `approval_status`. | `PK: id`, `FK/UNIQUE: user_id → users.id` (1:1) |
| 4 | `doctor_availability` | Recurring weekly schedule windows (day of week, start/end time, slot duration, active flag). | `PK: id`, `FK: doctor_id → doctor_profiles.id` (N:1) |
| 5 | `appointments` | Scheduled consultations linking patient & doctor, date/time slot, reason, status, cancellation reason. | `PK: id`, `FK: patient_id → patient_profiles.id`, `FK: doctor_id → doctor_profiles.id` |
| 6 | `medical_records` | Clinical encounter notes, chief complaint, diagnosis, observations, treatment summary. | `PK: id`, `FK: patient_id`, `FK: doctor_id`, `FK: appointment_id → appointments.id` |
| 7 | `prescriptions` | Prescription header linking authoring doctor, patient, and consultation/appointment, with issue date & notes. | `PK: id`, `FK: patient_id`, `FK: doctor_id`, `FK: appointment_id → appointments.id` |
| 8 | `prescription_items` | Normalized medication line items (medication name, dosage, frequency, duration, instructions). | `PK: id`, `FK: prescription_id → prescriptions.id` (N:1) |

*(Optional security-hardening extensions—`refresh_tokens` and `audit_logs`—are documented separately outside the core 8-table ERD in [database-schema.md Section 11](docs/architecture/database-schema.md#11-optional-security-hardening-extensions-outside-core-8-table-erd).)*

---

## 15. Security Considerations

Security is designed as a **first-class architectural layer**, not a post-MVP add-on. Full technical details, layered diagrams, and sequence workflows are documented in [docs/architecture/system-architecture.md](docs/architecture/system-architecture.md).

- **Password Storage:** BCrypt hashing (`strength = 10` minimum; `12` recommended in production) via Spring Security `BCryptPasswordEncoder`. Plaintext passwords are never logged, returned, or persisted.
- **JWT Access & Refresh Strategy:**
  - Short-lived Access Token (15 min) signed with asymmetric RSA or strong HMAC secret (≥ 256-bit) stored in environment/Secrets Manager, kept **in memory** on the client (never `localStorage` where XSS can exfiltrate it).
  - Refresh Token (7 days) delivered via **`HttpOnly`, `Secure`, `SameSite=Strict` cookie**, rotated on every refresh and revocable on logout.
- **Authorization & IDOR Prevention:** Both role-level (`@PreAuthorize("hasRole('...')")`) and **service-layer ownership checks** ensure a patient can only access records where `record.patient.userId == currentUserId`, and doctors only access patients tied to an assigned appointment.
- **SQL Injection & XSS Prevention:** Parameterized JPA/Hibernate queries (zero raw string concatenation), strict DTO allow-listing (preventing mass assignment), React default output escaping, and Content Security Policy (CSP) headers.
- **Input Validation:** Dual-layer validation — Zod schemas on the client + Jakarta Bean Validation (`@Valid`, `@NotBlank`, `@Email`, `@Size`, `@Future`) on the server.
- **CORS & Transport Security:** Strict origin allowlist in Spring Security CORS config (no wildcard `*` with credentials), HTTPS/TLS enforced at the reverse proxy/AWS Load Balancer.
- **PHI Protection & Audit Logging:** Structured application logs redact emails, names, diagnoses, medications, tokens, and request bodies. Key security/data events (login, failed login, doctor approval, record access, prescription creation) are logged with `actorUserId`, `action`, `resourceType`, `resourceId`, and `timestamp`.
- **Regulatory Disclaimer:** VitalSync's blueprint incorporates HIPAA/DPDP security principles (encryption, least privilege, auditability, data minimization), **but is not a certified production EHR** and must undergo formal legal, compliance, penetration testing, and BAA/hosting review before storing real patient data.

---

## 16. Error Handling Strategy

### 16.1 Backend Standardized Error Contract
A centralized `@RestControllerAdvice` (`GlobalExceptionHandler`) intercepts all exceptions and returns a consistent JSON error payload (aligned with RFC 7807 principles) without leaking stack traces or internal SQL details:

```json
{
  "timestamp": "2026-12-29T10:30:00Z",
  "status": 400,
  "error": "VALIDATION_ERROR",
  "message": "Request validation failed. Please review the highlighted fields.",
  "path": "/api/appointments",
  "fieldErrors": {
    "appointmentDate": "Appointment date must be today or in the future"
  },
  "traceId": "9f2c4a1e-8b3d-4c11-a2e1"
}
```

### 16.2 HTTP Status Code Mapping
| Status | Error Code | Usage |
| :---: | :--- | :--- |
| `400 Bad Request` | `VALIDATION_ERROR` / `INVALID_STATE_TRANSITION` | Malformed JSON, Bean Validation failures, invalid date range |
| `401 Unauthorized` | `AUTHENTICATION_REQUIRED` / `TOKEN_EXPIRED` | Missing, malformed, or expired JWT / invalid credentials |
| `403 Forbidden` | `ACCESS_DENIED` | Valid JWT but insufficient role or failed ownership/IDOR check |
| `404 Not Found` | `RESOURCE_NOT_FOUND` | Unknown entity ID (safe non-leaking message) |
| `409 Conflict` | `DUPLICATE_EMAIL` / `SLOT_ALREADY_BOOKED` | Unique constraint violation or concurrent appointment collision |
| `422 Unprocessable Entity` | `BUSINESS_RULE_VIOLATION` | Booking unapproved doctor, slot outside doctor availability |
| `500 Internal Server Error` | `INTERNAL_ERROR` | Unexpected failure; generic client message + `traceId` logged internally |

### 16.3 Frontend Error Handling
- **Axios Response Interceptor:** Automatically attempts a single queued refresh on `401 TOKEN_EXPIRED`; on failure clears auth state and redirects to `/login`.
- **Form-Level Feedback:** Maps `fieldErrors` directly into React Hook Form `setError()` fields for instant inline clarity.
- **UI States:** Standardized empty states, skeleton loading states, toast notifications for transient mutations, and a React Error Boundary fallback for unexpected render crashes.

---

## 17. Responsive Design Requirements

VitalSync targets a **Healthcare SaaS** aesthetic (clean light surfaces, deep navy `#0F2942`, clinical teal `#0D9488`, soft neutral slate backgrounds, subtle shadows, rounded cards, minimal clutter).

### Core Viewports (Minimum 3 Required for Sprint 13 Figma)
| Viewport | Breakpoint | Layout Pattern | Navigation Behavior |
| :--- | :--- | :--- | :--- |
| **Desktop** | `≥ 1280px` (Design baseline: `1440×900`) | 2–4 column KPI grids, split booking calendar + summary panel, full multi-column data tables | Fixed left sidebar (`240px`) + sticky top header |
| **Tablet** | `768px – 1279px` (Design baseline: `768×1024`) | 2-column KPI grids, compact table columns with priority visibility | Collapsible icon-rail or slide-over drawer sidebar |
| **Mobile** | `≤ 767px` (Design baseline: `390×844`) | Single-column stacked cards, full-width primary CTAs (`min-height: 44px`), tables transform into summary cards | Top bar + hamburger drawer (with quick bottom tabs for core Patient actions) |

Detailed screen-by-screen specifications across all 8 screens and 3 viewports (`1440px`, `768px`, `390px`) are documented in [design/wireframe-specifications.md](design/wireframe-specifications.md), with design tokens and Figma build instructions in [design/figma-link.md](design/figma-link.md).

---

## 18. Future Scope

Beyond the 4-sprint MVP, VitalSync's modular monolith architecture allows progressive evolution into:
- **Multi-Branch / Multi-Tenant Clinics** with tenant-scoped authorization.
- **Lab Reports & Diagnostic Imaging Attachments** via S3 pre-signed URLs and virus scanning.
- **Asynchronous Notifications & Appointment Reminders** via AWS SES/SNS + scheduled workers.
- **HL7 FHIR R4 Data Export** for interoperability with hospital systems.
- **Observability Stack** (Prometheus + Grafana / AWS CloudWatch dashboards & distributed tracing).
- **Enhanced Security Controls** (MFA/TOTP, IP-based rate limiting, field-level encryption for sensitive medical text).

---

## 19. Development Roadmap (Sprints 14–17)

| Sprint | Focus Area | Key Deliverables | Exit Criteria |
| :--- | :--- | :--- | :--- |
| **Sprint 14** | Foundation, Auth & Role Shells | • Monorepo/repo setup (`frontend/`, `backend/`)<br>• MySQL 8 + Flyway `V1__init_schema.sql`<br>• Spring Security + JWT access/refresh + BCrypt<br>• `POST /api/auth/*` endpoints<br>• React + Vite + TS + Tailwind + Shadcn UI setup<br>• Login/Register UI + Role-guarded dashboard shells | Users can register, log in, refresh tokens, log out, and land on role-specific empty/summary dashboards securely. |
| **Sprint 15** | Core Clinical Operations | • Patient & Doctor profile CRUD<br>• Admin user list & doctor approval flow<br>• Doctor weekly availability management<br>• Appointment booking, double-booking guard & status transitions<br>• Medical records creation & authorized viewing | Full scheduling loop works end-to-end; unapproved doctors are hidden; cross-patient access returns `403`. |
| **Sprint 16** | Prescriptions, Validation & UX Polish | • Multi-item prescription creation & read-only views<br>• Full Zod + Bean Validation parity<br>• Loading skeletons, empty/error states & responsive mobile polish<br>• Pagination/search filters + print-friendly Rx view<br>• *Optional non-clinical AI helper ONLY if all P0 features pass QA* | All P0 user journeys complete across Desktop, Tablet, and Mobile with clean UX states and error handling. |
| **Sprint 17** | Quality, Security, Docker & AWS | • JUnit 5/Mockito/integration tests + Postman suite<br>• Security review (RBAC, IDOR, CORS, headers, secret scanning)<br>• Dockerfiles + `docker-compose.yml`<br>• GitHub Actions CI/CD workflow<br>• AWS deployment (RDS MySQL + ECS/EC2 + S3/CloudFront)<br>• Final Swagger/OpenAPI & deployment docs | Green CI pipeline, passing test suite, zero critical security gaps, deployed demo environment & complete documentation. |

---

## 20. Figma Design Link

| Artifact | Status | URL |
| :--- | :--- | :--- |
| **VitalSync Figma Blueprint** (Desktop `1440px`, Tablet `768px`, Mobile `390px`) | ⏳ **Figma File Not Yet Created** (Blueprint ready: [figma-link.md](design/figma-link.md) & [wireframe-specifications.md](design/wireframe-specifications.md)) | `[PENDING — Public Figma URL to be added after actual design creation]` |

> *No Figma file has been created yet. Exact design system tokens, component guidelines, and screen-by-screen instructions are documented in [design/figma-link.md](design/figma-link.md) and [design/wireframe-specifications.md](design/wireframe-specifications.md).*

---

## 21. Architecture Diagram Links

| Diagram | Source File | Exported Image Status |
| :--- | :--- | :--- |
| **System Architecture Diagram** (Layered architecture + Auth/Booking/Prescription flows) | [docs/architecture/system-architecture.md](docs/architecture/system-architecture.md) *(Phase 3 ✅)* | ⏳ `docs/architecture/system-architecture.png` — *Not yet exported* |
| **Entity-Relationship Diagram (ERD)** (8 Normalized MySQL 8 Tables) | [docs/architecture/database-schema.md](docs/architecture/database-schema.md) *(Phase 2 ✅)* | ⏳ `docs/architecture/er-diagram.png` — *Not yet exported* |

> *Diagrams will be authored in export-ready Mermaid syntax so they can be rendered directly on GitHub and exported to `.png` / `.svg`. No fake image files are included.*

---

## 22. Repository Structure & Phase Tracker

```text
prodesk-capstone-VitalSync/
│
├── README.md                              # [Phase 1–5 ✅] Executive PRD, Blueprint Index & Submission Status
├── Prompts.md                             # [Phase 5 ✅] Documented AI planning prompts (10 areas)
├── .gitignore                             # [Phase 1 ✅] Docs + React/Vite + Spring Boot rules
│
├── docs/
│   ├── requirements/
│   │   └── project-requirements.md        # [Phase 1 ✅] Detailed requirements, rules, ADRs & traceability
│   │
│   ├── architecture/
│   │   ├── database-schema.md             # [Phase 2 ✅] 8-table MySQL schema + Mermaid ERD
│   │   ├── er-diagram.png                 # [Export ⏳] Exported PNG from Mermaid ERD (manual action)
│   │   ├── system-architecture.md         # [Phase 3 ✅] System, workflows & security architecture
│   │   └── system-architecture.png        # [Export ⏳] Exported PNG from Mermaid architecture (manual action)
│   │
│   ├── api/
│   │   └── api-specification.md           # [Phase 3 ✅] Full REST API contract & validation rules
│   │
│   └── submission/
│       └── final-audit-report.md          # [Phase 5 ✅] Final capstone audit & submission readiness report
│
└── design/
    ├── figma-link.md                      # [Phase 4 ✅] Figma placeholder, viewport checklist & tokens
    └── wireframe-specifications.md        # [Phase 4 ✅] Detailed specs for all 8 screens (Desktop/Tablet/Mobile)
```

### Sprint 13 Submission Status Summary

| Deliverable Category | Status | Details |
| :--- | :---: | :--- |
| **Completed Documentation** | ✅ Complete | PRD, Requirements/RTM, 8-table DB Schema + DDL + Mermaid ERD, 19-endpoint API Spec, System & Security Architecture + 4 Mermaid diagrams, Design System + 8-screen wireframes, `Prompts.md`, and [final-audit-report.md](docs/submission/final-audit-report.md). |
| **Actual Figma Creation** | ⏳ Pending Manual Action | Build `VitalSync-EHR-Sprint13-Blueprint` in Figma using [design/figma-link.md](design/figma-link.md) & [design/wireframe-specifications.md](design/wireframe-specifications.md), then replace the pending URL placeholder. |
| **Mermaid PNG Exports** | ⏳ Pending Manual Action | Export `docs/architecture/er-diagram.png` and `docs/architecture/system-architecture.png` from the verified Mermaid sources. |
| **Public GitHub Repo Verification** | ⏳ Pending Manual Action | Push repository to GitHub (`prodesk-capstone-VitalSync`), verify native Mermaid rendering and zero secrets. |
| **Demo Video & Portal Submission** | ⏳ Pending Manual Action | Record capstone walkthrough video and submit verified GitHub, Figma, and video links to Prodesk. |

---

### Document Revision History
| Version | Date | Phase | Summary |
| :--- | :--- | :--- | :--- |
| `0.1.0` | 2026-12-29 | Phase 1 | Initial comprehensive PRD, TypeScript recommendation, RBAC matrix, requirements traceability, and repository setup. |
| `0.2.0` | 2026-12-29 | Phase 2 | Completed MySQL 8 database architecture (`database-schema.md`) with 8 core tables, composite FK integrity, anti-double-booking design, DDL, and Mermaid ERD; finalized TypeScript strict mode, Flyway, and springdoc-openapi decisions. |
| `0.3.0` | 2026-12-29 | Phase 3 | Completed REST API specification (`api-specification.md`, 19 core endpoints) and System & Security Architecture (`system-architecture.md`, 4 export-ready Mermaid diagrams). |
| `0.4.0` | 2026-12-29 | Phase 4 | Completed UI/UX Design System & Figma guide (`design/figma-link.md`) and 8-screen responsive wireframe specifications (`design/wireframe-specifications.md`); locked `PENDING` & `SUSPENDED` doctor lifecycle rules. |
| `0.5.0` | 2026-12-29 | Phase 5 | Created `Prompts.md` (10 prompt areas) and `docs/submission/final-audit-report.md`; completed final repository-wide audit, Mermaid check, link verification, and submission readiness tracker. |
