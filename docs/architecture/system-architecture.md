# VitalSync — System & Security Architecture

> **Companion Documents:** [README.md](../../README.md) | [project-requirements.md](../requirements/project-requirements.md) | [database-schema.md](../architecture/database-schema.md) | [api-specification.md](../api/api-specification.md)  
> **Phase:** Sprint 13 — Phase 3 (System & Security Architecture)  
> **Architecture Style:** Modular Monolith (Spring Boot 3 / Java 21) + SPA (React / Vite / TypeScript) + MySQL 8  
> **Diagram Image Export:** `docs/architecture/system-architecture.png` — *⏳ Pending export from Mermaid diagram below*  
> **Prototype Notice:** *Architectural blueprint for a capstone prototype — **not** a HIPAA/GDPR/DPDP-certified production EHR.*

---

## 1. High-Level System Architecture

VitalSync separates presentation, security/business orchestration, and relational persistence into clean, stateless layers optimized for maintainability, horizontal scalability, and strict healthcare privacy boundaries.

### 1.1 Export-Ready High-Level Architecture Diagram

> **Export Instructions:** Paste into [mermaid.live](https://mermaid.live), VS Code Mermaid preview, or `mmdc` to export `docs/architecture/system-architecture.png`.

```mermaid
flowchart TB
    subgraph Client["Client Browser (Desktop / Tablet / Mobile)"]
        UI["React 18 + Vite + TypeScript\nTailwind CSS + Shadcn UI\nRedux Toolkit + RHF + Zod"]
        AX["Axios Client\nBearer JWT Interceptor + Refresh Queue"]
        UI --> AX
    end

    subgraph Edge["Transport & Edge Layer (Planned AWS)"]
        HTTPS["HTTPS / TLS 1.2+\nCORS Allowlist + Security Headers"]
    end

    subgraph Backend["Spring Boot 3 Backend (Java 21, Docker Container)"]
        SEC["Spring Security 6 Filter Chain\nJWT Auth Filter + BCrypt + @PreAuthorize"]
        EXC["GlobalExceptionHandler\n@RestControllerAdvice (RFC 7807-style)"]
        CTRL["Controller Layer\nREST Endpoints + @Valid DTOs"]
        SVC["Service Layer\n@Transactional Business Logic\nRBAC + Ownership / IDOR Guards"]
        REPO["Repository Layer\nSpring Data JPA / Hibernate"]
        API_DOC["springdoc-openapi\nSwagger UI / OpenAPI 3"]

        SEC --> CTRL
        CTRL --> SVC
        SVC --> REPO
        CTRL -.-> EXC
        SVC -.-> EXC
        CTRL -.-> API_DOC
    end

    subgraph Data["Data Persistence Layer"]
        DB[("MySQL 8.0+ (InnoDB, utf8mb4)\n8 Core Tables + Flyway Migrations\nAWS RDS Target")]
    end

    subgraph Ops["Observability & Delivery (Sprint 17)"]
        LOGS["Structured JSON Logs\nPHI Redacted + traceId MDC"]
        CICD["GitHub Actions CI/CD\nBuild, Test, Scan, Deploy"]
    end

    AX -->|"REST API / JSON"| HTTPS
    HTTPS --> SEC
    REPO -->|"JDBC / HikariCP (Prepared Statements)"| DB
    SVC -.-> LOGS
    CICD -.->|"Builds & Deploys"| Backend
    CICD -.->|"Builds & Deploys"| Client
```

---

## 2. React Frontend Architecture

### 2.1 Technology Decisions
- **React 18+ with Vite & TypeScript (`strict: true`)**: Fast builds and compile-time safety across API DTOs, role enums, and nullable clinical fields.
- **Tailwind CSS + Shadcn UI (Radix primitives)**: Accessible (WCAG 2.1 AA) UI components with full code ownership and consistent healthcare SaaS tokens.
- **Redux Toolkit**: Centralized global state for `auth` (in-memory `accessToken`, decoded user profile/role), and UI preferences. Local form inputs stay in React Hook Form.
- **React Hook Form + Zod**: Performant form state with schema-driven validation mirroring Spring Bean Validation rules.
- **Axios**: Single configured HTTP instance (`withCredentials: true` for `HttpOnly` refresh cookies) handling Bearer token injection, `401` single-flight refresh queuing, and error normalization.

### 2.2 Planned Frontend Directory Structure (Sprint 14 Blueprint)
```text
frontend/src/
├── app/                # Store config (Redux Toolkit), router, providers
├── api/                # Axios instance, interceptors, typed API service modules
├── components/
│   ├── ui/             # Shadcn UI primitives (Button, Card, Dialog, Table, Skeleton)
│   ├── layout/         # AppShell, Sidebar, TopHeader, MobileDrawer, RoleLayouts
│   └── feedback/       # ErrorBoundary, EmptyState, StatusBadge, LoadingSkeleton
├── features/           # Feature-sliced modules
│   ├── auth/           # Login, Register, authSlice, ProtectedRoute
│   ├── patient/        # Dashboard, Profile, DoctorSearch
│   ├── doctor/         # Dashboard, AvailabilityEditor
│   ├── appointments/   # BookingFlow, AppointmentTable, StatusModals
│   ├── records/        # MedicalRecordTimeline, RecordForm
│   ├── prescriptions/  # PrescriptionList, PrescriptionDetail, PrescriptionForm
│   └── admin/          # AnalyticsDashboard, UserDirectory, DoctorApprovalQueue
├── types/              # TypeScript interfaces matching OpenAPI DTOs
├── schemas/            # Zod validation schemas
└── utils/              # Date/timezone formatting, error mappers
```

---

## 3. Spring Boot Layered Architecture

The backend is structured as a **package-by-feature Modular Monolith** in **Java 21 + Spring Boot 3**, avoiding premature microservice network complexity while preserving crisp module boundaries.

```text
backend/src/main/java/com/vitalsync/
├── config/             # SecurityConfig, CorsConfig, OpenApiConfig, TimezoneProperties
├── security/           # JwtService, JwtAuthFilter, UserPrincipal, SecurityUtils
├── common/             # ApiError, GlobalExceptionHandler, TraceIdFilter, PageResponse
├── auth/               # AuthController, AuthService, DTOs
├── user/               # User entity, UserRepository, Role enum
├── patient/            # PatientController, PatientService, PatientProfile, Repo, DTOs
├── doctor/             # DoctorController, DoctorService, DoctorProfile, DoctorAvailability, Repos, DTOs
├── appointment/        # AppointmentController, AppointmentService, Appointment, Repo, DTOs
├── medicalrecord/      # MedicalRecordController, MedicalRecordService, MedicalRecord, Repo, DTOs
├── prescription/       # PrescriptionController, PrescriptionService, Prescription, PrescriptionItem, Repos, DTOs
└── admin/              # AdminController, AdminService, DTOs
```

---

## 4. Controller, Service, Repository & Entity Responsibilities

| Layer | Strict Responsibility | Strictly Forbidden |
| :--- | :--- | :--- |
| **Controller (`@RestController`)** | HTTP routing, `@Valid` DTO binding, `@PreAuthorize` coarse role gate, returning `ResponseEntity<DTO>` with explicit status codes. | Business logic, direct repository calls, returning JPA `@Entity` objects, reading `userId` from request bodies for `/my` routes. |
| **Service (`@Service`)** | Business invariants, `@Transactional` boundaries, state-machine guards, **ownership/IDOR checks**, pessimistic/optimistic lock coordination, entity↔DTO mapping. | HttpServletResponse manipulation, raw SQL concatenation, trusting frontend roles/IDs. |
| **Repository (`JpaRepository`)** | Parameterized JPQL/derived queries, pagination (`Pageable`), `@Lock(PESSIMISTIC_WRITE)` queries, approved-doctor predicates at query level. | Returning unmasked sensitive columns to Admin projections, business decisions. |
| **Entity (`@Entity`)** | Clean JPA mapping to the **8 core MySQL 8 tables**, `@Enumerated(EnumType.STRING)`, `@Version` on `Appointment`, `LAZY` fetch defaults. | Direct JSON serialization, Lombok `@Data` with cyclic `toString()`/`equals()` on bidirectional relations, `ddl-auto=update`. |

---

## 5. Authentication & Authorization Flow

### 5.1 Request Security Pipeline
1. `TraceIdFilter` assigns/propagates `X-Trace-Id` into SLF4J MDC.
2. `CorsFilter` validates `Origin` against the configured allowlist (with `allowCredentials = true`).
3. `JwtAuthenticationFilter` reads `Authorization: Bearer <token>`, validates signature & expiration, verifies claims, and populates `SecurityContextHolder` with `UserPrincipal(userId, role)`.
4. Spring Security `AuthorizationFilter` + method-level `@PreAuthorize("hasRole('...')")` enforce role gates.
5. **Service-Layer Ownership Check** verifies resource-level authorization against the database (`user_id == currentUserId`, assigned doctor, or `CONFIRMED`/`COMPLETED` relationship).

### 5.2 Authentication Sequence Diagram (Export-Ready Mermaid)

```mermaid
sequenceDiagram
    autonumber
    actor U as User (Browser)
    participant FE as React SPA (Redux + Axios)
    participant API as Spring Boot API
    participant SEC as Spring Security + JwtService
    participant DB as MySQL 8 (users)

    U->>FE: Submit email & password (/login)
    FE->>API: POST /api/auth/login
    API->>DB: SELECT user BY lowercase(email)
    DB-->>API: User (password_hash, role, is_active)
    API->>SEC: BCrypt.matches(raw, hash) & verify is_active
    alt Invalid credentials or inactive
        SEC-->>FE: 401 INVALID_CREDENTIALS / 403 ACCOUNT_INACTIVE
    else Valid active user
        SEC-->>API: Mint Access JWT (15m) + Refresh Token (7d)
        API-->>FE: 200 OK (JSON accessToken) + Set-Cookie HttpOnly vs_refresh
        FE->>FE: Store accessToken IN MEMORY (Redux)
    end

    Note over FE,API: Protected API Call & Silent Token Refresh
    FE->>API: GET /api/patients/me (Bearer expired JWT)
    API-->>FE: 401 TOKEN_EXPIRED
    FE->>API: POST /api/auth/refresh (Cookie: vs_refresh)
    API->>SEC: Validate & rotate refresh token
    API->>DB: Verify users.is_active == true
    DB-->>API: Active
    API-->>FE: 200 OK (new accessToken) + rotated HttpOnly cookie
    FE->>API: Retry GET /api/patients/me (new Bearer JWT)
    API-->>FE: 200 OK (Patient profile DTO)

    Note over FE,API: Logout
    U->>FE: Click Logout
    FE->>API: POST /api/auth/logout
    API-->>FE: 204 No Content (Clear cookie Max-Age=0)
    FE->>FE: Clear Redux accessToken & redirect /login
```

---

## 6. JWT Access & Refresh Token Lifecycle

| Stage | Behavior | Security Rationale |
| :--- | :--- | :--- |
| **Issuance** | Access JWT (`15 min`, signed HMAC-SHA256 `≥ 256-bit` or RS256 from Secrets Manager); Refresh Token (`7 days`) in `HttpOnly; Secure; SameSite=Strict; Path=/api/auth` cookie. | Short access TTL limits stolen-token blast radius; `HttpOnly` shields refresh token from XSS. |
| **Claims Minimization** | `sub` (`userId`), `role`, `iat`, `exp`, `jti`. | Zero PII/PHI inside JWT payload (Base64-decodable by anyone). |
| **Rotation** | Every `POST /api/auth/refresh` issues a new access JWT and replaces the refresh cookie. | Limits replay window; pairs cleanly with optional `V2` `refresh_tokens` SHA-256 hash table for reuse detection. |
| **Account Suspension** | Suspending a doctor sets `users.is_active = false` atomically and revokes active refresh sessions (`V2` `refresh_tokens` when enabled); `refresh` re-queries `users.is_active` so suspended accounts are blocked immediately on refresh/login (≤ 15 min max access JWT TTL without active introspection). | Prevents suspended doctors from retaining ongoing access. |
| **Client Single-Flight Queue** | Axios interceptor queues concurrent `401` requests behind **one** refresh call so parallel dashboard fetches do not race rotation. | Prevents spurious forced logouts. |

---

## 7. Appointment Booking Sequence & Anti-Double-Booking Concurrency

### 7.1 Export-Ready Appointment Booking Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    actor P as Patient
    participant FE as React SPA
    participant CTRL as AppointmentController
    participant SVC as AppointmentService (@Transactional)
    participant DB as MySQL 8 (InnoDB)

    P->>FE: Select doctor, date & slot
    FE->>CTRL: POST /api/appointments (doctorId, date, startTime, reason)
    CTRL->>CTRL: @Valid DTO + @PreAuthorize("hasRole('PATIENT')")
    CTRL->>SVC: bookAppointment(currentUserId, request)
    SVC->>DB: SELECT patient_profiles WHERE user_id = currentUserId
    SVC->>DB: SELECT doctor_profiles JOIN users FOR UPDATE (row lock)
    DB-->>SVC: Locked doctor row (approval_status, is_active)

    alt Doctor not APPROVED or inactive
        SVC-->>FE: 422 BUSINESS_RULE_VIOLATION
    else Doctor valid
        SVC->>SVC: Check slot is in future (CLINIC_TIMEZONE -> UTC)
        SVC->>DB: Verify active doctor_availability covers slot & duration
        SVC->>DB: CHECK EXISTS overlapping PENDING/CONFIRMED appointment
        alt Overlap found
            SVC-->>FE: 409 SLOT_ALREADY_BOOKED
        else Slot free
            SVC->>DB: INSERT appointments (status=PENDING, end_time computed)
            alt Unique Key uq_appointments_active_slot violated
                DB-->>SVC: ER_DUP_ENTRY (1062)
                SVC-->>FE: 409 SLOT_ALREADY_BOOKED
            else Insert succeeded
                DB-->>SVC: Commit transaction (lock released)
                SVC-->>CTRL: AppointmentResponseDTO
                CTRL-->>FE: 201 Created
            end
        end
    end
```

### 7.2 Anti-Double-Booking Summary *(3-Layer Defense — matches `database-schema.md` Section 6)*
1. **Pessimistic Row Lock (`FOR UPDATE`)** on `doctor_profiles` serializes concurrent booking attempts per doctor (prevents partial-overlap races with zero contention across other doctors).
2. **MySQL 8 `STORED` Generated Column + Unique Key** (`active_slot_key` = `1` for `PENDING`/`CONFIRMED`, `NULL` otherwise) guarantees exact-slot uniqueness while preserving history and instantly reopening cancelled/rejected slots.
3. **JPA `@Version` Optimistic Locking** (`appointments.version`) prevents silent lost updates when a patient cancels at the same instant a doctor approves/completes.

---

## 8. Prescription Creation Workflow

### 8.1 Export-Ready Prescription Creation Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    actor D as Doctor
    participant FE as React SPA
    participant CTRL as PrescriptionController
    participant SVC as PrescriptionService (@Transactional)
    participant DB as MySQL 8 (InnoDB)

    D->>FE: Fill prescription form (>= 1 medication item)
    FE->>CTRL: POST /api/prescriptions (appointmentId, generalInstructions, items[])
    CTRL->>CTRL: @Valid (@NotEmpty items) + @PreAuthorize("hasRole('DOCTOR')")
    CTRL->>SVC: createPrescription(currentUserId, request)
    SVC->>DB: SELECT appointment JOIN doctor_profiles JOIN users
    DB-->>SVC: Appointment (id, patient_id, doctor_id, doctor.user_id, status)

    alt appointment.doctor.user_id != currentUserId
        SVC-->>FE: 403 ACCESS_DENIED
    else appointment.status NOT IN (CONFIRMED, COMPLETED)
        SVC-->>FE: 422 BUSINESS_RULE_VIOLATION
    else Authorized
        Note over SVC,DB: Single Atomic Transaction
        SVC->>DB: INSERT prescriptions (derived patient_id, doctor_id, status=ACTIVE)
        SVC->>DB: Batch INSERT prescription_items (linked to prescription_id)
        Note right of DB: Composite FK (appointment_id, patient_id, doctor_id) enforces attribution
        alt Any item fails
            DB-->>SVC: Rollback entire transaction
            SVC-->>FE: 400 / 500 error (zero orphan header)
        else Success
            DB-->>SVC: Commit transaction
            SVC-->>CTRL: PrescriptionResponseDTO (header + items[])
            CTRL-->>FE: 201 Created
        end
    end
```

---

## 9. Medical-Record Access Workflow

| Caller & Action | Endpoint | Backend Enforcement Rule |
| :--- | :--- | :--- |
| **Patient reading own records** | `GET /api/medical-records/my` | Resolves `patient_profiles.user_id = currentUserId` strictly from JWT. Never accepts external `patientId`. |
| **Doctor authoring consultation note** | `POST /api/medical-records` | Loads `Appointment` by `appointmentId`; requires `doctor.userId == currentUserId` AND `status IN ('CONFIRMED','COMPLETED')`. Derives `patient_id` & `doctor_id` server-side. |
| **Doctor reading patient history** | `GET /api/medical-records/patient/{patientId}` *(RTM helper)* | Requires `EXISTS (appointment WHERE doctor.user_id = currentUserId AND patient_id = :patientId AND status IN ('CONFIRMED','COMPLETED'))`. Unaccepted `PENDING`, `REJECTED`, or `CANCELLED` visits do **not** grant access (`403`). |
| **Admin attempting PHI read** | Any `/api/medical-records/*` or `/api/prescriptions/*` | Denied unconditionally with **`403 ACCESS_DENIED`** (BR-11 least privilege). |

---

## 10. Database Transaction Strategy

- **Default Read Optimization:** Service read methods declare `@Transactional(readOnly = true)` (skips Hibernate dirty-checking snapshots and prepares for future read-replica routing).
- **Atomic Write Boundaries:**
  - `register` → `users` + `patient_profiles` (or `doctor_profiles`) committed together.
  - `PUT /api/patients/me` → `users` (`full_name`, `phone`) + `patient_profiles` committed together.
  - `PUT /api/doctors/me/availability` → locks `doctor_profiles` (`FOR UPDATE`), validates no overlaps, replaces schedule atomically.
  - `POST /api/appointments` → locks `doctor_profiles` (`FOR UPDATE`), validates future/availability/overlap, inserts appointment.
  - `POST /api/prescriptions` → inserts `prescriptions` header + all `prescription_items` atomically (zero orphan headers).
- **Schema Management:** `spring.jpa.hibernate.ddl-auto=validate` — **Flyway** (`V1__init_schema.sql`) owns 100% of DDL evolution across dev, CI, and AWS RDS.
- **Isolation Level:** MySQL 8 InnoDB default `REPEATABLE READ` combined with explicit `SELECT ... FOR UPDATE` on doctor rows for scheduling writes.

---

## 11. Exception Handling Strategy

Centralized `@RestControllerAdvice` (`GlobalExceptionHandler`) maps exceptions cleanly to the **RFC 7807-style error envelope** documented in [api-specification.md Section 1.4](../api/api-specification.md#14-consistent-error-response-format-rfc-7807-style):

| Exception | HTTP Status | Error Code |
| :--- | :---: | :--- |
| `MethodArgumentNotValidException` / `ConstraintViolationException` | `400` | `VALIDATION_ERROR` (populates `fieldErrors`) |
| `InvalidStateTransitionException` | `400` | `INVALID_STATE_TRANSITION` |
| `BadCredentialsException` / `ExpiredJwtException` | `401` | `INVALID_CREDENTIALS` / `TOKEN_EXPIRED` |
| `AccessDeniedException` / `ResourceOwnershipException` / `AccountInactiveException` | `403` | `ACCESS_DENIED` / `ACCOUNT_INACTIVE` |
| `EntityNotFoundException` | `404` | `RESOURCE_NOT_FOUND` |
| `DataIntegrityViolationException` (email/license/slot unique) | `409` | `DUPLICATE_EMAIL` / `DUPLICATE_LICENSE` / `SLOT_ALREADY_BOOKED` |
| `ObjectOptimisticLockingFailureException` | `409` | `CONCURRENT_MODIFICATION` |
| `BusinessRuleViolationException` | `422` | `BUSINESS_RULE_VIOLATION` |
| Unhandled `Exception` | `500` | `INTERNAL_ERROR` (stack trace logged internally with `traceId` ONLY) |

---

## 12. Security Architecture

| Security Control | Implementation Blueprint |
| :--- | :--- |
| **Password Hashing** | `BCryptPasswordEncoder` (strength `10` dev / `12` prod); never logged or returned. |
| **JWT & Secret Management** | Signing keys injected via env vars / AWS Secrets Manager (`≥ 256-bit` secret or RS256 key pair); rotated cleanly; never committed to Git. |
| **RBAC & IDOR Defense** | Dual enforcement: `@PreAuthorize` role check + service-layer `userId` ownership check + composite FKs in MySQL. |
| **SQL Injection Prevention** | Parameterized Spring Data JPA / JPQL queries only; allow-listed `sort` fields; zero native string concatenation. |
| **XSS & CSP** | React JSX escaping by default; `Content-Security-Policy`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`. |
| **CSRF Protection** | Stateless Bearer API disables session CSRF tokens; refresh cookie uses `SameSite=Strict` + strict CORS origin allowlist (plus origin header check on `/api/auth/refresh` in prod). |
| **CORS Configuration** | Explicit frontend origin allowlist (no `*` wildcard with `allowCredentials(true)`). |
| **Transport & Cookie Security** | HTTPS/TLS 1.2+ enforced at ALB/CloudFront; HSTS enabled; refresh cookies marked `HttpOnly; Secure; SameSite=Strict`. |
| **PHI Protection & Redaction** | No diagnoses, allergies, medications, emails, or tokens in logs, URLs, or JWTs. Optional `V2` `audit_logs` records `actor_user_id`, `action`, `resource_type`, `resource_id`, `outcome`, and `trace_id` only. |
| **Rate Limiting (P1/Prod)** | Apply Bucket4j / API Gateway throttling on `/api/auth/login` and `/api/auth/register` to mitigate brute force & credential stuffing. |
| **Compliance Disclaimer** | VitalSync applies HIPAA/DPDP architectural principles (least privilege, encryption, auditability, data minimization), **but is a capstone planning prototype—not a certified production EHR.** Formal compliance audits, BAAs, encryption key management (KMS), and penetration testing are required before real patient data is stored. |

---

## 13. Logging & Monitoring

- **Structured Logging:** JSON-formatted SLF4J/Logback output (`timestamp`, `level`, `traceId`, `userId` [numeric only], `logger`, `message`) suitable for CloudWatch Logs / ELK.
- **Strict Redaction Policy:** Never log HTTP request/response bodies for `/api/auth/*`, `/api/patients/me`, `/api/medical-records/*`, or `/api/prescriptions/*`.
- **Health & Readiness:** Spring Boot Actuator exposing `/actuator/health` (DB ping + liveness/readiness probes) publicly to the load balancer only; `/actuator/metrics` and `/actuator/info` restricted internally.
- **Key Operational Alerts (Sprint 17 / Production):** Spike in `5xx` rate, repeated `401`/`403` bursts, DB connection pool exhaustion (HikariCP active ≈ max), and RDS disk/CPU thresholds.

---

## 14. Docker & AWS Deployment Architecture *(Planned for Sprint 17)*

### 14.1 Containerization Strategy
- **Frontend Image:** Multi-stage `Dockerfile` — Stage 1 (`node:20-alpine`) builds Vite static bundle; Stage 2 (`nginx:alpine`) serves static assets with SPA fallback routing, security headers, and gzip/brotli.
- **Backend Image:** Multi-stage `Dockerfile` — Stage 1 (`maven:3.9-eclipse-temurin-21`) builds JAR (`-DskipTests` in image stage after CI tests pass); Stage 2 (`eclipse-temurin:21-jre-alpine`) runs as **non-root user**.
- **Local Dev Orchestration:** `docker-compose.yml` running `mysql:8.0`, `backend`, and `frontend` with health checks and `.env.example` template (no committed secrets).

### 14.2 Planned AWS Target Topology
- **Frontend:** Amazon S3 + CloudFront (TLS, edge caching, SPA rewrite).
- **Ingress:** Application Load Balancer (HTTPS/TLS 1.2+ via ACM certificate) routing `/api/*` to backend.
- **Compute:** ECS Fargate (or EC2 + Docker) running stateless Spring Boot containers across private subnets.
- **Database:** Amazon RDS for MySQL 8.0 in **private subnets only** (encryption at rest AES-256, automated backups, security group allowing port `3306` exclusively from backend SG).
- **Secrets:** AWS Secrets Manager injecting `DB_PASSWORD`, `JWT_SECRET`, and `CORS_ALLOWED_ORIGINS` at container startup.
- **CI/CD (GitHub Actions):**
  1. **PR / Push:** Lint + `tsc --noEmit` + Vite build; Maven test (JUnit 5 + Mockito + Testcontainers) + secret scan.
  2. **Main Merge:** Build Docker images → push to Amazon ECR → deploy to ECS/EC2 → smoke test `/actuator/health`.

---

## 15. Future Scalability Considerations

Because the Spring Boot API is **stateless** and the database follows **normalized 3NF with composite indexes**, VitalSync scales progressively without early rewrites:

1. **Horizontal API Scaling:** Add ECS Fargate tasks behind ALB (zero sticky sessions needed).
2. **Database Tuning:** HikariCP sizing, composite covering indexes (already defined in Phase 2), and **RDS Read Replicas** for heavy `readOnly = true` doctor searches & Admin analytics.
3. **Caching & Token Revocation:** Introduce **Amazon ElastiCache (Redis)** for hot `GET /api/doctors` catalog pages, rate limiting counters, and fast refresh-token revocation checks.
4. **Object Storage (P2):** Offload future lab PDFs/images to encrypted private S3 buckets accessed via short-lived pre-signed URLs.
5. **Async Messaging (P2):** Decouple email/SMS appointment reminders via AWS SQS + SES/SNS so booking latency stays low.
6. **Module Extraction Path:** Feature-packaged Spring modules (`appointment`, `prescription`, etc.) can be split into independent services only if organizational scale genuinely warrants microservices.
