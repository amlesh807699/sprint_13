# VitalSync — AI-Assisted Planning Prompts Log (`Prompts.md`)

> **Project:** VitalSync — Enterprise Healthcare Management & EHR System (`prodesk-capstone-VitalSync`)  
> **Phase:** Sprint 13 — Planning, Architecture & UI/UX Blueprint  
> **Transparency Notice:** *This log documents the AI-assisted prompts actually used across Phases 1–4 of Sprint 13, together with accurate focused reconstructions of sub-topics that were originally combined inside larger multi-section prompts. Each entry is explicitly labelled as either **Actual Session Prompt Excerpt** or **Reconstructed Focused Prompt**. No unperformed tool executions, fake screenshots, or fabricated Figma/deployment outputs are claimed.*

---

## Prompt Index

| # | Planning Area | Source Label | Related Documentation |
| :---: | :--- | :--- | :--- |
| 1 | Project selection and problem definition | Actual Session Prompt Excerpt | [README.md](README.md) |
| 2 | PRD and business requirements | Actual Session Prompt Excerpt | [README.md](README.md), [project-requirements.md](docs/requirements/project-requirements.md) |
| 3 | User roles and permissions | Reconstructed Focused Prompt | [README.md](README.md), [project-requirements.md](docs/requirements/project-requirements.md) |
| 4 | Database and ERD design | Actual Session Prompt Excerpt | [database-schema.md](docs/architecture/database-schema.md) |
| 5 | Data integrity and booking conflict prevention | Reconstructed Focused Prompt | [database-schema.md](docs/architecture/database-schema.md), [system-architecture.md](docs/architecture/system-architecture.md) |
| 6 | REST API design | Actual Session Prompt Excerpt | [api-specification.md](docs/api/api-specification.md) |
| 7 | Backend system architecture | Actual Session Prompt Excerpt | [system-architecture.md](docs/architecture/system-architecture.md) |
| 8 | Frontend architecture and state management | Reconstructed Focused Prompt | [README.md](README.md), [system-architecture.md](docs/architecture/system-architecture.md) |
| 9 | UI/UX design and responsive wireframes | Actual Session Prompt Excerpt | [figma-link.md](design/figma-link.md), [wireframe-specifications.md](design/wireframe-specifications.md) |
| 10 | Security, privacy, testing and deployment planning | Reconstructed Focused Prompt | [system-architecture.md](docs/architecture/system-architecture.md), [final-audit-report.md](docs/submission/final-audit-report.md) |

---

## 1. Project Selection and Problem Definition

- **Source Label:** *Actual Session Prompt Excerpt (Phase 1 — Master Prompt, Section 1)*
- **Objective:** Establish the VitalSync project identity, scope boundaries (planning only—no application code), business problem, and high-level objectives suitable for Prodesk IT Sprint 13.
- **Prompt:**
  > "I am completing Prodesk IT Sprint 13 — The Capstone Phase. My selected project is VitalSync: Enterprise Healthcare Management System (EHR). Act as a Senior Software Architect, Product Manager, UI/UX Designer, Database Architect, and Technical Documentation Engineer. This sprint is strictly for planning, documentation, UI/UX wireframes, and architecture. DO NOT build the functional application or start implementing backend/frontend business logic. Objective: Build a secure, responsive healthcare platform that connects doctors, patients, and administrators through a centralized application."
- **Expected Output:**
  - Clear problem statement, proposed solution, vision, measurable objectives, and target user personas.
  - Explicit capstone planning-prototype disclaimer (not a certified production EHR).
  - Clean documentation-only repository structure and `.gitignore`.
- **Related Documentation:** [README.md](README.md) (Sections 1–5), [.gitignore](.gitignore)

---

## 2. PRD and Business Requirements

- **Source Label:** *Actual Session Prompt Excerpt (Phase 1 — Master Prompt, Sections 4 & 11)*
- **Objective:** Produce a comprehensive GitHub-ready Product Requirements Document (PRD), realistic 4-sprint MVP prioritization (`P0`/`P1`/`P2`), domain business rules, user stories, acceptance criteria, and traceability matrix.
- **Prompt:**
  > "Start with Phase 1: Analyze the project requirements and produce the final PRD and repository documentation. Create a comprehensive professional README.md containing all 21 required sections including functional/non-functional requirements, P0/P1/P2 features, user journeys, routing, API overview, DB overview, security, error handling, responsive design, future scope, Sprints 14–17 roadmap, Figma placeholder, and diagram links. Keep the MVP realistic enough to complete in four sprints. Do not introduce video calling, complex AI diagnosis, or insurance integrations into the MVP. After completing Phase 1, perform a quality audit and wait for approval."
- **Expected Output:**
  - 21-section executive PRD in `README.md` with TypeScript vs. JavaScript recommendation.
  - Supporting engineering specification with business rules (`BR-01`–`BR-11`), Given/When/Then user stories, RTM, ADR summary, and risk register.
  - Explicit Phase 1 quality audit with zero fake links or app code.
- **Related Documentation:** [README.md](README.md), [docs/requirements/project-requirements.md](docs/requirements/project-requirements.md)

---

## 3. User Roles and Permissions

- **Source Label:** *Reconstructed Focused Prompt (derived from Phase 1 Master Prompt Section 3 & Phase 4 Final Business Decisions)*
- **Objective:** Define least-privilege RBAC and resource-ownership policies across `PATIENT`, `DOCTOR` (`PENDING`, `APPROVED`, `REJECTED`, `SUSPENDED`), and `ADMIN`—preventing cross-patient IDOR and restricting raw clinical PHI exposure.
- **Prompt:**
  > "Design VitalSync around three roles: PATIENT, DOCTOR, and ADMIN. Define a full RBAC permissions matrix and ownership rules ensuring patients can never access another patient's private medical information. Enforce that pending doctors can log in only to view a Pending Approval dashboard without accessing appointments or clinical tools, suspended doctors have users.is_active = false with active sessions revoked, only approved and active doctors can accept appointments and access authorized clinical records (CONFIRMED or COMPLETED appointments), and admins manage accounts and aggregate metrics without unrestricted clinical PHI access."
- **Expected Output:**
  - Complete RBAC permissions matrix in the PRD.
  - Explicit authorization rules (`BR-03`, `BR-07`, `BR-08`, `BR-11`) synchronized across API contracts, SQL ownership predicates, and UI navigation states.
- **Related Documentation:** [README.md](README.md#6-user-roles-and-permissions-rbac), [project-requirements.md](docs/requirements/project-requirements.md#2-core-domain-business-rules--invariants), [wireframe-specifications.md](design/wireframe-specifications.md#12-role-based-sidebar-navigation-matrix)

---

## 4. Database and ERD Design

- **Source Label:** *Actual Session Prompt Excerpt (Phase 2 — Database Architecture Request)*
- **Objective:** Design a normalized MySQL 8 relational schema limited strictly to 8 core domain tables, with Flyway compatibility, complete data dictionary, indexing strategy, reference DDL, and export-ready Mermaid ER diagram.
- **Prompt:**
  > "Proceed to Phase 2: Database Architecture for VitalSync. Use TypeScript strict mode, Java 21 + Spring Boot 3, MySQL 8, Flyway, and springdoc-openapi. Keep exactly 8 core domain tables in the primary ERD: users, patient_profiles, doctor_profiles, doctor_availability, appointments, medical_records, prescriptions, prescription_items. Document refresh_tokens and audit_logs as optional security-hardening extensions, not core ERD tables. Define every column, SQL data type, PK, FK, unique constraint, and index. Explain relationships, UTC vs. clinic timezone handling, MySQL 8-compatible schema SQL, and an export-ready Mermaid ER diagram. Verify consistency with Phase 1 docs."
- **Expected Output:**
  - Column-level dictionary with `InnoDB`, `utf8mb4`, `ENUM` statuses, `DECIMAL(10,2)` strictly for `consultation_fee`, and no plaintext passwords.
  - Export-ready Mermaid `erDiagram` with strictly 8 core tables.
  - Complete `V1__init_schema.sql` reference DDL (documentation only).
  - Separate documentation for optional `V2` `refresh_tokens` and `audit_logs` tables.
- **Related Documentation:** [docs/architecture/database-schema.md](docs/architecture/database-schema.md)

---

## 5. Data Integrity and Booking Conflict Prevention

- **Source Label:** *Reconstructed Focused Prompt (derived from Phase 2 tasks 4–5 & Phase 3 concurrency requirements)*
- **Objective:** Eliminate double-booking race conditions, misattributed clinical records, and lost concurrent status updates using native MySQL 8 and Spring Boot JPA mechanisms.
- **Prompt:**
  > "Design VitalSync's appointment booking workflow to prevent double-booking atomically while keeping CANCELLED and REJECTED appointments for audit history. Combine database-level uniqueness, transactional locking for partial time-slot overlaps, and optimistic locking for concurrent status transitions. Also guarantee at the database level that medical_records and prescriptions can never reference a patient_id or doctor_id different from their parent appointment."
- **Expected Output:**
  - MySQL 8 `STORED` generated column (`active_slot_key`) + `UNIQUE KEY (doctor_id, appointment_date, start_time, active_slot_key)`.
  - Transactional `SELECT ... FOR UPDATE` pessimistic lock on `doctor_profiles` with interval overlap validation.
  - JPA `@Version` optimistic lock column (`appointments.version`).
  - Composite FK `(appointment_id, patient_id, doctor_id)` referencing `appointments (id, patient_id, doctor_id)`.
- **Related Documentation:** [database-schema.md](docs/architecture/database-schema.md#6-concurrency-safe-anti-double-booking-design), [system-architecture.md](docs/architecture/system-architecture.md#7-appointment-booking-sequence--anti-double-booking-concurrency)

---

## 6. REST API Design

- **Source Label:** *Actual Session Prompt Excerpt (Phase 3 — Part A Request)*
- **Objective:** Document all 19 core REST API endpoints with complete request/response JSON contracts, validation rules, authorization/IDOR checks, RFC 7807-style errors, and HTTP status codes aligned 1:1 with the 8-table schema.
- **Prompt:**
  > "Create docs/api/api-specification.md. Document all 19 existing core endpoints from README.md without inventing new core contracts. For every endpoint include HTTP method and URL, description, required role, authentication requirements, request and response JSON examples, validation rules, authorization and ownership checks, HTTP status codes, and error scenarios. Enforce IDOR prevention, CONFIRMED/COMPLETED gate for doctor historical record access, Admin PHI restrictions, and server-side derivation of user IDs and roles. Define a consistent RFC 7807-style error response."
- **Expected Output:**
  - Full contract specification for all 19 core endpoints across Auth, Patients, Doctors, Appointments, Medical Records, Prescriptions, and Admin.
  - Consistent error envelope (`timestamp`, `status`, `error`, `message`, `path`, `fieldErrors`, `traceId`).
  - Clear Appendix A separating non-core supporting RTM read endpoints.
- **Related Documentation:** [docs/api/api-specification.md](docs/api/api-specification.md)

---

## 7. Backend System Architecture

- **Source Label:** *Actual Session Prompt Excerpt (Phase 3 — Part B Request)*
- **Objective:** Define the Spring Boot 3 / Java 21 modular monolith layered architecture, transaction strategy, exception handling, JWT lifecycle, and export-ready Mermaid sequence/architecture diagrams.
- **Prompt:**
  > "Create docs/architecture/system-architecture.md covering high-level architecture, React frontend architecture, Spring Boot layered architecture, Controller/Service/Repository/Entity responsibilities, authentication and authorization flow, JWT access and refresh token lifecycle, appointment booking sequence, anti-double-booking concurrency handling, prescription creation workflow, medical-record access workflow, database transaction strategy, exception handling, security architecture, logging and monitoring, Docker and AWS deployment architecture, and future scalability. Create export-ready Mermaid diagrams for high-level system architecture, authentication sequence, appointment booking sequence, and prescription creation sequence."
- **Expected Output:**
  - Complete 15-section system & security architecture document aligned with all approved stack technologies.
  - 4 export-ready Mermaid diagrams (1 architecture flowchart + 3 sequence diagrams).
  - Cross-document audit verifying alignment across PRD, RTM, DB, API, and Architecture docs.
- **Related Documentation:** [docs/architecture/system-architecture.md](docs/architecture/system-architecture.md)

---

## 8. Frontend Architecture and State Management

- **Source Label:** *Reconstructed Focused Prompt (derived from Phase 1 Master Prompt Section 2 & Phase 3 Part B item 2)*
- **Objective:** Standardize the React + Vite + TypeScript (`strict: true`) frontend folder layout, role-guarded routing, Redux Toolkit auth state, Axios single-flight refresh interceptor, and React Hook Form + Zod validation strategy.
- **Prompt:**
  > "Recommend and justify TypeScript vs. JavaScript for VitalSync's frontend. Design a maintainable React + Vite + TypeScript architecture using Tailwind CSS, Shadcn UI, React Router v6 protected role layouts, Redux Toolkit storing the short-lived JWT access token strictly in memory (never localStorage), an Axios response interceptor queuing concurrent 401 refreshes via HttpOnly cookies, and React Hook Form + Zod schemas mirroring backend Jakarta Bean Validation rules."
- **Expected Output:**
  - ADR-001 justifying TypeScript (`strict: true`).
  - Feature-sliced `frontend/src/` blueprint and complete React Router route tree.
  - Standardized client-side error handling (`fieldErrors` mapping, Error Boundary, skeletons, empty states).
- **Related Documentation:** [README.md](README.md#92-key-technology-recommendation-typescript-vs-javascript), [README.md](README.md#12-application-routing-structure), [system-architecture.md](docs/architecture/system-architecture.md#2-react-frontend-architecture)

---

## 9. UI/UX Design and Responsive Wireframes

- **Source Label:** *Actual Session Prompt Excerpt (Phase 4 — UI/UX & Figma Blueprint Request)*
- **Objective:** Define an accessible enterprise healthcare SaaS design system, a practical Figma build guide (honest placeholder URL—no fabricated Figma file), and detailed responsive wireframes across all 8 core screens and 3 viewports (`1440px`, `768px`, `390px`).
- **Prompt:**
  > "Proceed to Phase 4: UI/UX Design and Figma Blueprint. Create design/figma-link.md and design/wireframe-specifications.md. Use Primary Navy #0F2942, Clinical Teal #0D9488, Background #F8FAFC, Surface #FFFFFF, Primary Text #172B3A, Secondary Text #64748B, Success #16A34A, Warning #D97706, Error #DC2626, and Inter typography. Design all 8 core screens across Desktop 1440px, Tablet 768px, and Mobile 390px—including Pending Approval and Suspended doctor states. Do not generate fake screenshots or fake Figma URLs, and do not write functional application code."
- **Expected Output:**
  - Color/typography tokens with WCAG 2.1 AA contrast analysis (flagging `#0F766E` for 14px white button text).
  - Practical 5-page Figma creation guide, reusable components/variants, Auto Layout, and export steps.
  - Detailed layouts, navigation, cards/tables/forms, states, and mobile fallbacks for all 8 screens.
- **Related Documentation:** [design/figma-link.md](design/figma-link.md), [design/wireframe-specifications.md](design/wireframe-specifications.md)

---

## 10. Security, Privacy, Testing and Deployment Planning

- **Source Label:** *Reconstructed Focused Prompt (derived from Phase 1 Master Prompt Sections 9 & 11, Phase 3 Part B items 13–15, and Phase 5 Audit)*
- **Objective:** Establish defense-in-depth security controls, PHI privacy safeguards, Sprint 17 testing/CI/CD/Docker/AWS deployment topology, and final capstone submission verification without premature code implementation.
- **Prompt:**
  > "Document VitalSync's complete security, privacy, testing, and deployment blueprint: BCrypt password hashing, JWT access/refresh security, RBAC and IDOR prevention, SQLi/XSS/CSRF/CORS protections, HTTPS, PHI log redaction, HIPAA/DPDP regulatory prototype disclaimer, structured monitoring with Actuator, multi-stage Docker builds, GitHub Actions CI/CD, and AWS RDS/ECS/S3/Secrets Manager target architecture. Perform a final repository-wide audit verifying consistency, diagram syntax, link integrity, and honest pending manual actions."
- **Expected Output:**
  - Security architecture control table and logging/redaction policy.
  - Sprint 17 Docker, CI/CD, and AWS deployment plan.
  - Final submission readiness audit report with explicit `PASS` / `FAIL` / `PENDING MANUAL ACTION` / `NOT APPLICABLE` statuses.
- **Related Documentation:** [system-architecture.md](docs/architecture/system-architecture.md#12-security-architecture), [README.md](README.md#19-development-roadmap-sprints-1417), [docs/submission/final-audit-report.md](docs/submission/final-audit-report.md)
