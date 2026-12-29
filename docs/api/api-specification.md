# VitalSync — REST API Specification

> **Companion Documents:** [README.md](../../README.md) | [project-requirements.md](../requirements/project-requirements.md) | [database-schema.md](../architecture/database-schema.md) | [system-architecture.md](../architecture/system-architecture.md)  
> **Phase:** Sprint 13 — Phase 3 (API Contract & System Architecture)  
> **API Style:** Stateless RESTful JSON over HTTPS (`Content-Type: application/json`, UTF-8)  
> **OpenAPI Implementation (Sprint 14):** `springdoc-openapi-starter-webmvc-ui` (`/swagger-ui.html`, `/v3/api-docs`)  
> **Core Contract Scope:** All **19 core endpoints** defined in [README.md Section 13](../../README.md#13-api-architecture-overview)

---

## 1. Global API Conventions

### 1.1 Base URL & Versioning Note
- **Local Dev Base URL:** `http://localhost:8080/api`
- **Production Target Base URL:** `https://api.<domain>/api`
- **Versioning Strategy:** MVP endpoints use `/api/...` per the Sprint 13 contract. If breaking changes or external partner integrations are introduced post-MVP, `/api/v2/...` can be routed at the API gateway / reverse proxy layer without modifying Sprint 14–17 clients.

### 1.2 Authentication & Token Transport
| Token Type | Lifetime | Transport | Storage on Client |
| :--- | :---: | :--- | :--- |
| **Access Token (JWT)** | `15 minutes` | `Authorization: Bearer <accessToken>` header | **In memory** (Redux auth slice; **never** `localStorage`/`sessionStorage`) |
| **Refresh Token** | `7 days` | `Set-Cookie: vs_refresh=<token>; HttpOnly; Secure; SameSite=Strict; Path=/api/auth` | Managed exclusively by browser cookie jar (invisible to JS/XSS) |

- **JWT Claims:** `sub` (`userId` as string), `role` (`PATIENT` | `DOCTOR` | `ADMIN`), `iat`, `exp`, `jti` (unique token ID). No PHI (no email, phone, diagnosis, or allergies) is embedded in JWT claims.
- **Identity Trust Rule:** Backend endpoints **always** derive `currentUserId` and `currentRole` from the verified `SecurityContextHolder` JWT—**never** from client-supplied `userId`, `patientId`, `doctorId`, or `role` fields on protected/self-scoped operations.

### 1.3 Pagination, Sorting & Date/Time Formatting
- **Paginated List Response Envelope** (for `GET /api/doctors`, `GET /api/appointments/my`, `GET /api/medical-records/my`, `GET /api/prescriptions/my`, `GET /api/admin/users`):
  ```json
  {
    "content": [],
    "page": 0,
    "size": 20,
    "totalElements": 42,
    "totalPages": 3,
    "hasNext": true
  }
  ```
- **Query Params:** `page` (default `0`, `>= 0`), `size` (default `20`, `1–100`), `sort` (allow-listed fields only to prevent injection).
- **Date & Time Serialization** *(aligned with [database-schema.md Section 8](../architecture/database-schema.md#8-utc-storage--clinic-timezone-handling))*:
  - Audit/event instants (`createdAt`, `updatedAt`, `issuedAt`, `cancelledAt`, `statusUpdatedAt`): **ISO-8601 UTC** (e.g., `"2026-12-29T10:30:00Z"`).
  - Pure calendar dates (`dateOfBirth`, `appointmentDate`, `followUpDate`): **`YYYY-MM-DD`** (e.g., `"2027-01-10"`).
  - Clinic-local slot times (`startTime`, `endTime`): **`HH:mm:ss`** (e.g., `"09:30:00"`), paired with `clinicTimezone` (e.g., `"Asia/Kolkata"`).

### 1.4 Consistent Error Response Format (RFC 7807-Style)
All `4xx`/`5xx` responses are emitted by `GlobalExceptionHandler` (`@RestControllerAdvice`) using the standard envelope defined in [README.md Section 16](../../README.md#16-error-handling-strategy). Stack traces, SQL errors, and internal class names are **never** returned.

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

| Field | Type | Description |
| :--- | :--- | :--- |
| `timestamp` | `string` (ISO-8601 UTC) | Time the error occurred. |
| `status` | `integer` | HTTP status code (matches response header). |
| `error` | `string` (enum code) | Machine-readable code (`VALIDATION_ERROR`, `AUTHENTICATION_REQUIRED`, `TOKEN_EXPIRED`, `INVALID_CREDENTIALS`, `ACCESS_DENIED`, `RESOURCE_NOT_FOUND`, `DUPLICATE_EMAIL`, `DUPLICATE_LICENSE`, `SLOT_ALREADY_BOOKED`, `CONCURRENT_MODIFICATION`, `INVALID_STATE_TRANSITION`, `BUSINESS_RULE_VIOLATION`, `ACCOUNT_INACTIVE`, `INTERNAL_ERROR`). |
| `message` | `string` | Safe, user-presentable explanation (analogous to RFC 7807 `detail`). |
| `path` | `string` | Request URI (analogous to RFC 7807 `instance`). |
| `fieldErrors` | `object \| null` | Optional map of invalid field paths → constraint messages (`null` when not a validation error). |
| `traceId` | `string` | Correlation ID matched with server logs for safe troubleshooting. |

### 1.5 Security & Data Access Summary (Applies Across All Endpoints)
1. **Strict Patient Isolation (Zero IDOR):** Patients can read/write **only** rows where `patient_profiles.user_id == currentUserId`.
2. **Doctor Clinical Access Gate:** Doctors may view a patient's historical medical records or create records/prescriptions **only** when assigned to an appointment with that patient whose status is **`CONFIRMED` or `COMPLETED`** *(never for unaccepted `PENDING`, `REJECTED`, or `CANCELLED` appointments)*.
3. **Admin Least-Privilege PHI Boundary:** `ADMIN` endpoints return identity/operational metadata only. Admins are **denied (`403`)** from `GET /api/medical-records/*` and `GET /api/prescriptions/*` and do **not** receive `allergies` or `reasonForVisit` fields.
4. **Database Alignment:** JSON camelCase fields map 1:1 to snake_case columns in the **8 core MySQL 8 tables** (`users`, `patient_profiles`, `doctor_profiles`, `doctor_availability`, `appointments`, `medical_records`, `prescriptions`, `prescription_items`). `password_hash` and `active_slot_key` are **never** serialized.

---

## 2. Core Endpoints Index (All 19 Contract Endpoints)

| # | Module | Method | Endpoint | Required Role | Auth |
| :---: | :--- | :---: | :--- | :--- | :---: |
| 1 | Auth | `POST` | `/api/auth/register` | Public | None |
| 2 | Auth | `POST` | `/api/auth/login` | Public | None |
| 3 | Auth | `POST` | `/api/auth/refresh` | Public | Refresh Cookie |
| 4 | Auth | `POST` | `/api/auth/logout` | Any Authenticated | Bearer JWT / Cookie |
| 5 | Patients | `GET` | `/api/patients/me` | `PATIENT` | Bearer JWT |
| 6 | Patients | `PUT` | `/api/patients/me` | `PATIENT` | Bearer JWT |
| 7 | Doctors | `GET` | `/api/doctors` | Any Authenticated | Bearer JWT |
| 8 | Doctors | `GET` | `/api/doctors/{id}` | Any Authenticated | Bearer JWT |
| 9 | Doctors | `PUT` | `/api/doctors/me/availability` | `DOCTOR` | Bearer JWT |
| 10 | Appointments | `POST` | `/api/appointments` | `PATIENT` | Bearer JWT |
| 11 | Appointments | `GET` | `/api/appointments/my` | `PATIENT`, `DOCTOR` | Bearer JWT |
| 12 | Appointments | `PATCH` | `/api/appointments/{id}/status` | `DOCTOR` | Bearer JWT |
| 13 | Appointments | `PATCH` | `/api/appointments/{id}/cancel` | `PATIENT`, `DOCTOR`, `ADMIN` | Bearer JWT |
| 14 | Medical Records | `GET` | `/api/medical-records/my` | `PATIENT` | Bearer JWT |
| 15 | Medical Records | `POST` | `/api/medical-records` | `DOCTOR` | Bearer JWT |
| 16 | Prescriptions | `GET` | `/api/prescriptions/my` | `PATIENT`, `DOCTOR` | Bearer JWT |
| 17 | Prescriptions | `POST` | `/api/prescriptions` | `DOCTOR` | Bearer JWT |
| 18 | Admin | `GET` | `/api/admin/users` | `ADMIN` | Bearer JWT |
| 19 | Admin | `PATCH` | `/api/admin/doctors/{id}/status` | `ADMIN` | Bearer JWT |

---

## 3. Authentication Module (Endpoints 1–4)

### 3.1 `POST /api/auth/register`
- **Description:** Registers a new `PATIENT` account (default) or submits a `DOCTOR` onboarding account (`approval_status = 'PENDING'`). Writes atomically to `users` and the corresponding profile table (`patient_profiles` or `doctor_profiles`).
- **Required Role:** Public
- **Authentication:** None required.
- **Request JSON Example (Patient — default):**
  ```json
  {
    "fullName": "Aarav Mehta",
    "email": "aarav.mehta@example.com",
    "password": "StrongPassword@123",
    "phone": "+919876543210",
    "accountType": "PATIENT"
  }
  ```
- **Request JSON Example (Doctor onboarding — requires Admin approval before login search visibility):**
  ```json
  {
    "fullName": "Dr. Priya Nair",
    "email": "priya.nair@clinic.example",
    "password": "DoctorPassword@123",
    "phone": "+919811122233",
    "accountType": "DOCTOR",
    "specialization": "Cardiology",
    "licenseNumber": "MCI-2021-88421",
    "yearsExperience": 8,
    "consultationFee": 800.00
  }
  ```
- **Response JSON Example (`201 Created`):**
  ```json
  {
    "userId": 101,
    "fullName": "Aarav Mehta",
    "email": "aarav.mehta@example.com",
    "role": "PATIENT",
    "isActive": true,
    "profileId": 55,
    "doctorApprovalStatus": null,
    "createdAt": "2026-12-29T10:30:00Z"
  }
  ```
- **Validation Rules:**
  - `fullName`: required, `2–120` chars, trimmed.
  - `email`: required, valid email format, max `191` chars, normalized to lowercase before uniqueness check.
  - `password`: required, `8–72` chars (BCrypt 72-byte limit), must include uppercase, lowercase, digit, and special character.
  - `phone`: optional, E.164 regex (`^\+?[1-9]\d{7,14}$`), max `20` chars.
  - `accountType`: optional (defaults to `PATIENT`), allowed values **`PATIENT` | `DOCTOR` ONLY**.
  - When `accountType == "DOCTOR"`: `specialization` (`2–100` chars), `licenseNumber` (`3–64` chars), `yearsExperience` (`0–80`), and `consultationFee` (`>= 0.00`, 2 decimals max) are required.
- **Authorization & Ownership Checks:** Public endpoint; **hard-blocks `accountType = "ADMIN"`** (`403 ACCESS_DENIED` or `400 VALIDATION_ERROR`) and forces `doctor_profiles.approval_status = 'PENDING'` server-side regardless of any extra fields sent (no mass assignment).
- **HTTP Status Codes & Error Scenarios:**
  - `201 Created` — Account and profile created.
  - `400 Bad Request` — `VALIDATION_ERROR` (missing fields, weak password, invalid doctor metadata).
  - `403 Forbidden` — `ACCESS_DENIED` (attempted self-registration as `ADMIN`).
  - `409 Conflict` — `DUPLICATE_EMAIL` (`uq_users_email`) or `DUPLICATE_LICENSE` (`uq_doctor_license_number`).
  - `500 Internal Server Error` — `INTERNAL_ERROR`.

---

### 3.2 `POST /api/auth/login`
- **Description:** Authenticates an active user with email and password, returns a short-lived JWT access token in the JSON body, and sets an `HttpOnly` refresh token cookie.
- **Required Role:** Public
- **Authentication:** None required.
- **Request JSON Example:**
  ```json
  {
    "email": "aarav.mehta@example.com",
    "password": "StrongPassword@123"
  }
  ```
- **Response Headers:**
  ```http
  Set-Cookie: vs_refresh=<opaque-or-jwt-refresh-token>; HttpOnly; Secure; SameSite=Strict; Path=/api/auth; Max-Age=604800
  ```
- **Response JSON Example (`200 OK`):**
  ```json
  {
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "tokenType": "Bearer",
    "expiresInSeconds": 900,
    "user": {
      "id": 101,
      "fullName": "Aarav Mehta",
      "email": "aarav.mehta@example.com",
      "role": "PATIENT",
      "profileId": 55,
      "doctorApprovalStatus": null
    }
  }
  ```
- **Validation Rules:** `email` required valid format (normalized lowercase); `password` required non-blank (`max 72`).
- **Authorization & Ownership Checks:**
  - Verifies BCrypt hash via `PasswordEncoder.matches()` (never string equality).
  - Rejects deactivated users (`users.is_active == false`) with `403 ACCOUNT_INACTIVE`.
  - Uses a **generic** `"Invalid email or password"` message on bad email/password to prevent user enumeration.
  - Note: A `DOCTOR` with `PENDING` status **can** log in to view a restricted *Pending Approval* dashboard (`GET` own profile/status only); all availability, appointment, medical-record, and prescription endpoints remain blocked until `approval_status == 'APPROVED'`. A `SUSPENDED` doctor has `users.is_active == false` and is blocked at login (`403 ACCOUNT_INACTIVE`).
- **HTTP Status Codes & Error Scenarios:**
  - `200 OK` — Authenticated; access token + cookie issued.
  - `400 Bad Request` — `VALIDATION_ERROR`.
  - `401 Unauthorized` — `INVALID_CREDENTIALS`.
  - `403 Forbidden` — `ACCOUNT_INACTIVE` (account suspended/deactivated by Admin).

---

### 3.3 `POST /api/auth/refresh`
- **Description:** Rotates the refresh token from the `HttpOnly` cookie and issues a fresh JWT access token (and a new rotated refresh cookie).
- **Required Role:** Public (requires valid refresh cookie)
- **Authentication:** `Cookie: vs_refresh=<token>` (no expired Bearer header required).
- **Request JSON Example:** Empty body `{}` (token read from cookie only).
- **Response Headers:**
  ```http
  Set-Cookie: vs_refresh=<new-rotated-refresh-token>; HttpOnly; Secure; SameSite=Strict; Path=/api/auth; Max-Age=604800
  ```
- **Response JSON Example (`200 OK`):**
  ```json
  {
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "tokenType": "Bearer",
    "expiresInSeconds": 900
  }
  ```
- **Validation Rules:** Cookie `vs_refresh` must be present, properly signed/valid, unexpired, and not revoked *(when optional `V2` `refresh_tokens` table is enabled)*.
- **Authorization & Ownership Checks:** Re-checks `users.is_active == true` from the database before issuing a new access token so suspended accounts lose access within ≤ 15 minutes.
- **HTTP Status Codes & Error Scenarios:**
  - `200 OK` — New access token issued; refresh cookie rotated.
  - `401 Unauthorized` — `AUTHENTICATION_REQUIRED` / `TOKEN_EXPIRED` (missing, malformed, expired, or revoked refresh token).
  - `403 Forbidden` — `ACCOUNT_INACTIVE` (user deactivated since last login).

---

### 3.4 `POST /api/auth/logout`
- **Description:** Ends the current session by revoking the refresh token *(when `V2` `refresh_tokens` persistence is enabled)* and clearing the `vs_refresh` cookie (`Max-Age=0`).
- **Required Role:** Any Authenticated (`PATIENT`, `DOCTOR`, `ADMIN`)
- **Authentication:** Bearer JWT (and/or `vs_refresh` cookie).
- **Request JSON Example:** Empty body `{}`.
- **Response Headers:**
  ```http
  Set-Cookie: vs_refresh=; HttpOnly; Secure; SameSite=Strict; Path=/api/auth; Max-Age=0
  ```
- **Response Example:** `204 No Content` (empty body).
- **Validation Rules:** None. Idempotent if cookie is already absent.
- **Authorization & Ownership Checks:** Authenticated caller can revoke only their own refresh token cookie; client clears its in-memory Redux access token immediately.
- **HTTP Status Codes & Error Scenarios:**
  - `204 No Content` — Logged out and cookie cleared.
  - `401 Unauthorized` — `AUTHENTICATION_REQUIRED` (if valid Bearer JWT is required on logout route and missing).

---

## 4. Patients Module (Endpoints 5–6)

### 4.1 `GET /api/patients/me`
- **Description:** Retrieves the authenticated patient's combined identity summary (`users`) and clinical profile (`patient_profiles`).
- **Required Role:** `PATIENT`
- **Authentication:** `Authorization: Bearer <accessToken>`
- **Request JSON Example:** None (`GET`).
- **Response JSON Example (`200 OK`):**
  ```json
  {
    "patientProfileId": 55,
    "userId": 101,
    "fullName": "Aarav Mehta",
    "email": "aarav.mehta@example.com",
    "phone": "+919876543210",
    "dateOfBirth": "1994-06-15",
    "gender": "MALE",
    "bloodGroup": "O_POS",
    "allergies": "Penicillin",
    "address": "42 MG Road, Bengaluru",
    "emergencyContactName": "Rohan Mehta",
    "emergencyContactPhone": "+919876500001",
    "updatedAt": "2026-12-28T09:12:00Z"
  }
  ```
- **Validation Rules:** None.
- **Authorization & Ownership Checks:** Query resolves strictly via `WHERE patient_profiles.user_id = :currentUserId`. No ID parameter accepted—eliminates IDOR entirely. `DOCTOR` and `ADMIN` receive `403`.
- **HTTP Status Codes & Error Scenarios:**
  - `200 OK` — Profile returned.
  - `401 Unauthorized` — `AUTHENTICATION_REQUIRED` / `TOKEN_EXPIRED`.
  - `403 Forbidden` — `ACCESS_DENIED` (non-`PATIENT` role).
  - `404 Not Found` — `RESOURCE_NOT_FOUND` (profile missing due to inconsistent data).

---

### 4.2 `PUT /api/patients/me`
- **Description:** Updates mutable profile fields across `users` (`full_name`, `phone`) and `patient_profiles` inside a single `@Transactional` update.
- **Required Role:** `PATIENT`
- **Authentication:** `Authorization: Bearer <accessToken>`
- **Request JSON Example:**
  ```json
  {
    "fullName": "Aarav Mehta",
    "phone": "+919876543210",
    "dateOfBirth": "1994-06-15",
    "gender": "MALE",
    "bloodGroup": "O_POS",
    "allergies": "Penicillin, Peanuts",
    "address": "42 MG Road, Indiranagar, Bengaluru",
    "emergencyContactName": "Rohan Mehta",
    "emergencyContactPhone": "+919876500001"
  }
  ```
- **Response JSON Example (`200 OK`):** Same structure as `GET /api/patients/me` with updated fields and `updatedAt`.
- **Validation Rules:**
  - `fullName`: required, `2–120` chars.
  - `phone`, `emergencyContactPhone`: optional, E.164 format, max `20` chars.
  - `dateOfBirth`: optional, must be in the past (`@Past`).
  - `gender`: optional enum (`MALE` | `FEMALE` | `OTHER` | `PREFER_NOT_TO_SAY`).
  - `bloodGroup`: required enum (`A_POS` | `A_NEG` | `B_POS` | `B_NEG` | `AB_POS` | `AB_NEG` | `O_POS` | `O_NEG` | `UNKNOWN`).
  - `allergies`: optional, max `2000` chars.
  - `address`: optional, max `255` chars.
  - `emergencyContactName`: optional, max `120` chars.
- **Authorization & Ownership Checks:** Updates strictly the caller's own row (`user_id = currentUserId`). Strict DTO mapping ignores/forbids `email`, `role`, `isActive`, `passwordHash`, or `id` (prevents mass assignment / privilege escalation).
- **HTTP Status Codes & Error Scenarios:**
  - `200 OK` — Profile updated.
  - `400 Bad Request` — `VALIDATION_ERROR` (future DOB, invalid enum, bad phone format).
  - `401 Unauthorized` — `AUTHENTICATION_REQUIRED` / `TOKEN_EXPIRED`.
  - `403 Forbidden` — `ACCESS_DENIED` (non-`PATIENT` role).

---

## 5. Doctors Module (Endpoints 7–9)

### 5.1 `GET /api/doctors`
- **Description:** Returns a paginated list of **approved and active** doctors (`users.is_active = true AND doctor_profiles.approval_status = 'APPROVED'`).
- **Required Role:** Any Authenticated (`PATIENT`, `DOCTOR`, `ADMIN`)
- **Authentication:** `Authorization: Bearer <accessToken>`
- **Query Parameters:** `search` (optional name substring), `specialization` (optional exact/case-insensitive filter), `page` (`0`), `size` (`20`), `sort` (`fullName,asc` | `consultationFee,asc` | `yearsExperience,desc`).
- **Request JSON Example:** None (`GET /api/doctors?specialization=Cardiology&page=0&size=10`).
- **Response JSON Example (`200 OK`):**
  ```json
  {
    "content": [
      {
        "doctorProfileId": 12,
        "fullName": "Dr. Priya Nair",
        "specialization": "Cardiology",
        "yearsExperience": 8,
        "consultationFee": 800.00,
        "bio": "Non-invasive cardiologist focused on preventive heart care.",
        "approvalStatus": "APPROVED"
      }
    ],
    "page": 0,
    "size": 10,
    "totalElements": 1,
    "totalPages": 1,
    "hasNext": false
  }
  ```
- **Validation Rules:** `size` between `1` and `100`; `sort` field validated against strict allow-list (`fullName`, `consultationFee`, `yearsExperience`).
- **Authorization & Ownership Checks:** Repository query **always** enforces `approval_status = 'APPROVED' AND is_active = TRUE` for `PATIENT`/`DOCTOR` callers (BR-03). Never exposes personal `email`, `phone`, `passwordHash`, or `approvedByAdminId` in directory listings.
- **HTTP Status Codes & Error Scenarios:**
  - `200 OK` — Paginated list (may be empty).
  - `400 Bad Request` — `VALIDATION_ERROR` (invalid sort field or pagination bounds).
  - `401 Unauthorized` — `AUTHENTICATION_REQUIRED` / `TOKEN_EXPIRED`.

---

### 5.2 `GET /api/doctors/{id}`
- **Description:** Retrieves detailed public profile and active weekly availability windows for a single approved doctor (`{id}` = `doctor_profiles.id`).
- **Required Role:** Any Authenticated (`PATIENT`, `DOCTOR`, `ADMIN`)
- **Authentication:** `Authorization: Bearer <accessToken>`
- **Request JSON Example:** None (`GET /api/doctors/12`).
- **Response JSON Example (`200 OK`):**
  ```json
  {
    "doctorProfileId": 12,
    "fullName": "Dr. Priya Nair",
    "specialization": "Cardiology",
    "licenseNumber": "MCI-2021-88421",
    "yearsExperience": 8,
    "consultationFee": 800.00,
    "bio": "Non-invasive cardiologist focused on preventive heart care.",
    "approvalStatus": "APPROVED",
    "clinicTimezone": "Asia/Kolkata",
    "availability": [
      {
        "id": 31,
        "dayOfWeek": "MONDAY",
        "startTime": "09:00:00",
        "endTime": "13:00:00",
        "slotDurationMinutes": 30,
        "isActive": true
      }
    ]
  }
  ```
- **Validation Rules:** `id` must be a positive integer (`>= 1`).
- **Authorization & Ownership Checks:** Returns `404` if the doctor does not exist OR (for non-`ADMIN` / non-self callers) if `approval_status != 'APPROVED'` or `is_active == false`—prevents leaking unvetted or suspended doctor profiles.
- **HTTP Status Codes & Error Scenarios:**
  - `200 OK` — Doctor detail returned.
  - `401 Unauthorized` — `AUTHENTICATION_REQUIRED` / `TOKEN_EXPIRED`.
  - `404 Not Found` — `RESOURCE_NOT_FOUND` (missing or unapproved/inactive doctor).

---

### 5.3 `PUT /api/doctors/me/availability`
- **Description:** Atomically replaces the authenticated doctor's weekly recurring consultation windows in `doctor_availability`.
- **Required Role:** `DOCTOR`
- **Authentication:** `Authorization: Bearer <accessToken>`
- **Request JSON Example:**
  ```json
  {
    "windows": [
      {
        "dayOfWeek": "MONDAY",
        "startTime": "09:00:00",
        "endTime": "13:00:00",
        "slotDurationMinutes": 30,
        "isActive": true
      },
      {
        "dayOfWeek": "WEDNESDAY",
        "startTime": "14:00:00",
        "endTime": "18:00:00",
        "slotDurationMinutes": 30,
        "isActive": true
      }
    ]
  }
  ```
- **Response JSON Example (`200 OK`):**
  ```json
  {
    "doctorProfileId": 12,
    "clinicTimezone": "Asia/Kolkata",
    "windows": [
      {
        "id": 45,
        "dayOfWeek": "MONDAY",
        "startTime": "09:00:00",
        "endTime": "13:00:00",
        "slotDurationMinutes": 30,
        "isActive": true
      },
      {
        "id": 46,
        "dayOfWeek": "WEDNESDAY",
        "startTime": "14:00:00",
        "endTime": "18:00:00",
        "slotDurationMinutes": 30,
        "isActive": true
      }
    ],
    "updatedAt": "2026-12-29T11:00:00Z"
  }
  ```
- **Validation Rules:**
  - `windows`: required array (may be empty `[]` to clear availability; max `35` windows).
  - `dayOfWeek`: required enum (`MONDAY`–`SUNDAY`).
  - `startTime`, `endTime`: required `HH:mm:ss`; `startTime < endTime` (`chk_availability_time_range`).
  - `slotDurationMinutes`: required integer `10–120` (`chk_availability_slot_duration`), and `(endTime - startTime)` must be `>= slotDurationMinutes`.
  - No overlapping active windows on the same `dayOfWeek`.
- **Authorization & Ownership Checks:** Resolves `doctor_profiles` strictly via `user_id = currentUserId` inside a `SELECT ... FOR UPDATE` lock (prevents race with concurrent booking). Rejects `PENDING`/`REJECTED`/`SUSPENDED` doctors with `422 BUSINESS_RULE_VIOLATION` (or `403`).
- **HTTP Status Codes & Error Scenarios:**
  - `200 OK` — Schedule updated atomically.
  - `400 Bad Request` — `VALIDATION_ERROR` (`startTime >= endTime`, duration out of range, overlapping windows).
  - `401 Unauthorized` — `AUTHENTICATION_REQUIRED` / `TOKEN_EXPIRED`.
  - `403 Forbidden` — `ACCESS_DENIED` (non-`DOCTOR` role).
  - `409 Conflict` — `DUPLICATE_WINDOW` (`uq_doctor_availability_window`).
  - `422 Unprocessable Entity` — `BUSINESS_RULE_VIOLATION` (doctor account not `APPROVED`).

---

## 6. Appointments Module (Endpoints 10–13)

### 6.1 `POST /api/appointments`
- **Description:** Books a new appointment (`status = 'PENDING'`) with an `APPROVED` doctor inside an active availability slot, protected against double-booking by row lock + generated unique key.
- **Required Role:** `PATIENT`
- **Authentication:** `Authorization: Bearer <accessToken>`
- **Request JSON Example:**
  ```json
  {
    "doctorId": 12,
    "appointmentDate": "2027-01-11",
    "startTime": "09:30:00",
    "reasonForVisit": "Routine blood pressure follow-up"
  }
  ```
- **Response JSON Example (`201 Created`):**
  ```json
  {
    "id": 304,
    "patientId": 55,
    "doctorId": 12,
    "doctorName": "Dr. Priya Nair",
    "specialization": "Cardiology",
    "appointmentDate": "2027-01-11",
    "startTime": "09:30:00",
    "endTime": "10:00:00",
    "clinicTimezone": "Asia/Kolkata",
    "status": "PENDING",
    "reasonForVisit": "Routine blood pressure follow-up",
    "version": 0,
    "createdAt": "2026-12-29T11:15:00Z"
  }
  ```
- **Validation Rules:**
  - `doctorId`: required positive integer.
  - `appointmentDate`: required `YYYY-MM-DD`.
  - `startTime`: required `HH:mm:ss`. (`endTime` is **computed server-side** from the matching `doctor_availability.slot_duration_minutes` — client cannot spoof duration.)
  - `reasonForVisit`: optional, max `500` chars.
  - Combined `(appointmentDate, startTime)` converted in `CLINIC_TIMEZONE` must be strictly in the future (`BR-06`).
- **Authorization & Ownership Checks:** `patientId` is derived **exclusively** from `patient_profiles.user_id == currentUserId`. Service acquires `SELECT ... FROM doctor_profiles WHERE id = :doctorId FOR UPDATE`, verifies doctor is `APPROVED` and `users.is_active == true`, validates slot alignment against active `doctor_availability`, checks interval overlap, and inserts `PENDING`.
- **HTTP Status Codes & Error Scenarios:**
  - `201 Created` — Appointment created.
  - `400 Bad Request` — `VALIDATION_ERROR` (past date/time, malformed inputs).
  - `401 Unauthorized` — `AUTHENTICATION_REQUIRED` / `TOKEN_EXPIRED`.
  - `403 Forbidden` — `ACCESS_DENIED` (non-`PATIENT` role).
  - `404 Not Found` — `RESOURCE_NOT_FOUND` (doctor ID does not exist).
  - `409 Conflict` — `SLOT_ALREADY_BOOKED` (overlap detected or `uq_appointments_active_slot` violation).
  - `422 Unprocessable Entity` — `BUSINESS_RULE_VIOLATION` (doctor unapproved/inactive or slot outside availability/alignment).

---

### 6.2 `GET /api/appointments/my`
- **Description:** Returns paginated appointments scoped strictly to the authenticated caller: own bookings for `PATIENT`, assigned consultations for `DOCTOR`.
- **Required Role:** `PATIENT`, `DOCTOR`
- **Authentication:** `Authorization: Bearer <accessToken>`
- **Query Parameters:** `status` (optional enum), `fromDate` (optional `YYYY-MM-DD`), `toDate` (optional `YYYY-MM-DD`), `page` (`0`), `size` (`20`).
- **Request JSON Example:** None (`GET /api/appointments/my?status=CONFIRMED&page=0&size=20`).
- **Response JSON Example (`200 OK`):**
  ```json
  {
    "content": [
      {
        "id": 304,
        "patientId": 55,
        "patientName": "Aarav Mehta",
        "doctorId": 12,
        "doctorName": "Dr. Priya Nair",
        "specialization": "Cardiology",
        "appointmentDate": "2027-01-11",
        "startTime": "09:30:00",
        "endTime": "10:00:00",
        "clinicTimezone": "Asia/Kolkata",
        "status": "CONFIRMED",
        "reasonForVisit": "Routine blood pressure follow-up",
        "statusReason": null,
        "cancelledAt": null,
        "version": 1,
        "createdAt": "2026-12-29T11:15:00Z"
      }
    ],
    "page": 0,
    "size": 20,
    "totalElements": 1,
    "totalPages": 1,
    "hasNext": false
  }
  ```
- **Validation Rules:** `fromDate <= toDate` if both provided; `status` must match enum.
- **Authorization & Ownership Checks:** Scope predicate resolved purely from JWT:
  - `PATIENT` → `WHERE patient_profiles.user_id = :currentUserId`
  - `DOCTOR` → `WHERE doctor_profiles.user_id = :currentUserId`
  - `ADMIN` → `403 ACCESS_DENIED` on `/my` route (Admins use operational views without clinical `reasonForVisit`).
- **HTTP Status Codes & Error Scenarios:**
  - `200 OK` — Paginated appointment list.
  - `400 Bad Request` — `VALIDATION_ERROR` (invalid date range or status enum).
  - `401 Unauthorized` — `AUTHENTICATION_REQUIRED` / `TOKEN_EXPIRED`.
  - `403 Forbidden` — `ACCESS_DENIED` (`ADMIN` caller).

---

### 6.3 `PATCH /api/appointments/{id}/status`
- **Description:** Allows the assigned doctor to transition an appointment along the valid clinical state machine: `PENDING → CONFIRMED`, `PENDING → REJECTED`, or `CONFIRMED → COMPLETED`.
- **Required Role:** `DOCTOR`
- **Authentication:** `Authorization: Bearer <accessToken>`
- **Request JSON Example:**
  ```json
  {
    "status": "CONFIRMED",
    "statusReason": null,
    "version": 0
  }
  ```
- **Response JSON Example (`200 OK`):**
  ```json
  {
    "id": 304,
    "status": "CONFIRMED",
    "statusReason": null,
    "version": 1,
    "updatedAt": "2026-12-29T12:00:00Z"
  }
  ```
- **Validation Rules:**
  - `status`: required enum (`CONFIRMED` | `REJECTED` | `COMPLETED`). (`CANCELLED` must use `/cancel`; `PENDING` is invalid target.)
  - `statusReason`: optional, max `500` chars (recommended when `status == 'REJECTED'`).
  - `version`: required non-negative integer matching current `appointments.version` (optimistic locking).
- **Authorization & Ownership Checks:** Verifies `appointment.doctor.userId == currentUserId`; any mismatch returns `403 ACCESS_DENIED`. Verifies valid transition from current DB status (terminal states `REJECTED`/`CANCELLED`/`COMPLETED` cannot transition).
- **HTTP Status Codes & Error Scenarios:**
  - `200 OK` — Status updated; `version` incremented.
  - `400 Bad Request` — `VALIDATION_ERROR` / `INVALID_STATE_TRANSITION` (e.g., `COMPLETED → CONFIRMED`).
  - `401 Unauthorized` — `AUTHENTICATION_REQUIRED` / `TOKEN_EXPIRED`.
  - `403 Forbidden` — `ACCESS_DENIED` (non-`DOCTOR` or not the assigned doctor).
  - `404 Not Found` — `RESOURCE_NOT_FOUND`.
  - `409 Conflict` — `CONCURRENT_MODIFICATION` (stale `version`).

---

### 6.4 `PATCH /api/appointments/{id}/cancel`
- **Description:** Cancels an eligible `PENDING` or `CONFIRMED` appointment, recording `cancelled_by_user_id`, `cancelled_at` (UTC), and optional `status_reason`. Recomputes `active_slot_key` to `NULL` so the slot reopens immediately.
- **Required Role:** `PATIENT`, `DOCTOR`, `ADMIN`
- **Authentication:** `Authorization: Bearer <accessToken>`
- **Request JSON Example:**
  ```json
  {
    "reason": "Unable to travel on scheduled date",
    "version": 1
  }
  ```
- **Response JSON Example (`200 OK`):**
  ```json
  {
    "id": 304,
    "status": "CANCELLED",
    "statusReason": "Unable to travel on scheduled date",
    "cancelledByUserId": 101,
    "cancelledAt": "2026-12-30T08:00:00Z",
    "version": 2
  }
  ```
- **Validation Rules:** `reason` optional max `500` chars; `version` required non-negative integer.
- **Authorization & Ownership Checks:**
  - `PATIENT`: only if `appointment.patient.userId == currentUserId`.
  - `DOCTOR`: only if `appointment.doctor.userId == currentUserId`.
  - `ADMIN`: permitted for policy/operational override.
  - Fails with `403 ACCESS_DENIED` if caller fails ownership check.
- **HTTP Status Codes & Error Scenarios:**
  - `200 OK` — Appointment cancelled and slot reopened.
  - `400 Bad Request` — `INVALID_STATE_TRANSITION` (already `CANCELLED`, `REJECTED`, or `COMPLETED`).
  - `401 Unauthorized` — `AUTHENTICATION_REQUIRED` / `TOKEN_EXPIRED`.
  - `403 Forbidden` — `ACCESS_DENIED` (not owner/assigned doctor/admin).
  - `404 Not Found` — `RESOURCE_NOT_FOUND`.
  - `409 Conflict` — `CONCURRENT_MODIFICATION` (stale `version`).

---

## 7. Medical Records Module (Endpoints 14–15)

### 7.1 `GET /api/medical-records/my`
- **Description:** Returns the authenticated patient's chronological medical records (`medical_records`) in read-only mode.
- **Required Role:** `PATIENT`
- **Authentication:** `Authorization: Bearer <accessToken>`
- **Query Parameters:** `page` (`0`), `size` (`20`).
- **Request JSON Example:** None (`GET /api/medical-records/my?page=0&size=20`).
- **Response JSON Example (`200 OK`):**
  ```json
  {
    "content": [
      {
        "id": 88,
        "appointmentId": 304,
        "appointmentDate": "2027-01-11",
        "doctorId": 12,
        "doctorName": "Dr. Priya Nair",
        "specialization": "Cardiology",
        "chiefComplaint": "Mild intermittent headache and elevated home BP",
        "diagnosis": "Stage 1 Essential Hypertension",
        "clinicalNotes": "BP 138/88 mmHg seated. Heart sounds normal.",
        "treatmentPlan": "Low-sodium diet, daily BP log, start medication.",
        "followUpDate": "2027-02-11",
        "createdAt": "2027-01-11T04:40:00Z"
      }
    ],
    "page": 0,
    "size": 20,
    "totalElements": 1,
    "totalPages": 1,
    "hasNext": false
  }
  ```
- **Validation Rules:** `page >= 0`, `size` `1–100`.
- **Authorization & Ownership Checks:** Filtered strictly via `JOIN patient_profiles pp ON pp.id = mr.patient_id WHERE pp.user_id = :currentUserId`. `DOCTOR` and `ADMIN` receive `403 ACCESS_DENIED`. *(For doctor access to authorized patient history, see [Appendix A](#appendix-a--supporting-read-endpoints-referenced-in-rtm) `GET /api/medical-records/patient/{patientId}`.)*
- **HTTP Status Codes & Error Scenarios:**
  - `200 OK` — Paginated read-only records.
  - `401 Unauthorized` — `AUTHENTICATION_REQUIRED` / `TOKEN_EXPIRED`.
  - `403 Forbidden` — `ACCESS_DENIED` (non-`PATIENT` role, including `ADMIN`).

---

### 7.2 `POST /api/medical-records`
- **Description:** Creates a clinical consultation record (`medical_records`) linked to an assigned appointment.
- **Required Role:** `DOCTOR`
- **Authentication:** `Authorization: Bearer <accessToken>`
- **Request JSON Example:**
  ```json
  {
    "appointmentId": 304,
    "chiefComplaint": "Mild intermittent headache and elevated home BP",
    "diagnosis": "Stage 1 Essential Hypertension",
    "clinicalNotes": "BP 138/88 mmHg seated. Heart sounds normal.",
    "treatmentPlan": "Low-sodium diet, daily BP log, start medication.",
    "followUpDate": "2027-02-11"
  }
  ```
- **Response JSON Example (`201 Created`):**
  ```json
  {
    "id": 88,
    "appointmentId": 304,
    "patientId": 55,
    "doctorId": 12,
    "chiefComplaint": "Mild intermittent headache and elevated home BP",
    "diagnosis": "Stage 1 Essential Hypertension",
    "clinicalNotes": "BP 138/88 mmHg seated. Heart sounds normal.",
    "treatmentPlan": "Low-sodium diet, daily BP log, start medication.",
    "followUpDate": "2027-02-11",
    "createdAt": "2027-01-11T04:40:00Z"
  }
  ```
- **Validation Rules:**
  - `appointmentId`: required positive integer. (`patientId` and `doctorId` are **NOT** accepted in request—derived strictly from the appointment.)
  - `chiefComplaint`: required, `2–255` chars.
  - `diagnosis`: required, `2–255` chars.
  - `clinicalNotes`, `treatmentPlan`: optional, max `5000` chars each.
  - `followUpDate`: optional `YYYY-MM-DD`, must be `>= appointment.appointmentDate`.
- **Authorization & Ownership Checks:**
  - Verifies `appointment.doctor.userId == currentUserId`; mismatch → `403 ACCESS_DENIED`.
  - Verifies `appointment.status IN ('CONFIRMED', 'COMPLETED')`; otherwise → `422 BUSINESS_RULE_VIOLATION` (cannot chart on `PENDING`, `REJECTED`, or `CANCELLED` visits).
  - Composite FK `(appointment_id, patient_id, doctor_id)` enforces DB-level attribution integrity.
- **HTTP Status Codes & Error Scenarios:**
  - `201 Created` — Medical record saved.
  - `400 Bad Request` — `VALIDATION_ERROR`.
  - `401 Unauthorized` — `AUTHENTICATION_REQUIRED` / `TOKEN_EXPIRED`.
  - `403 Forbidden` — `ACCESS_DENIED` (non-`DOCTOR` or not assigned to appointment).
  - `404 Not Found` — `RESOURCE_NOT_FOUND` (appointment missing).
  - `422 Unprocessable Entity` — `BUSINESS_RULE_VIOLATION` (appointment status not `CONFIRMED`/`COMPLETED`).

---

## 8. Prescriptions Module (Endpoints 16–17)

### 8.1 `GET /api/prescriptions/my`
- **Description:** Returns paginated prescriptions with nested `prescription_items`: own prescriptions for `PATIENT`, or authored prescriptions for `DOCTOR`.
- **Required Role:** `PATIENT`, `DOCTOR`
- **Authentication:** `Authorization: Bearer <accessToken>`
- **Query Parameters:** `status` (optional `ACTIVE` | `CANCELLED`), `page` (`0`), `size` (`20`).
- **Request JSON Example:** None (`GET /api/prescriptions/my?page=0&size=20`).
- **Response JSON Example (`200 OK`):**
  ```json
  {
    "content": [
      {
        "id": 41,
        "appointmentId": 304,
        "patientId": 55,
        "patientName": "Aarav Mehta",
        "doctorId": 12,
        "doctorName": "Dr. Priya Nair",
        "specialization": "Cardiology",
        "status": "ACTIVE",
        "generalInstructions": "Monitor blood pressure every morning for 2 weeks.",
        "issuedAt": "2027-01-11T04:45:00Z",
        "items": [
          {
            "id": 112,
            "medicationName": "Amlodipine",
            "dosage": "5 mg",
            "frequency": "Once daily",
            "duration": "30 days",
            "instructions": "Take in the morning with water"
          }
        ]
      }
    ],
    "page": 0,
    "size": 20,
    "totalElements": 1,
    "totalPages": 1,
    "hasNext": false
  }
  ```
- **Validation Rules:** `status` optional enum (`ACTIVE` | `CANCELLED`); `page >= 0`, `size` `1–100`.
- **Authorization & Ownership Checks:**
  - `PATIENT` → scoped strictly to `patient_profiles.user_id = :currentUserId`.
  - `DOCTOR` → scoped strictly to `doctor_profiles.user_id = :currentUserId`.
  - `ADMIN` → **`403 ACCESS_DENIED`** (Admin PHI boundary — BR-11).
- **HTTP Status Codes & Error Scenarios:**
  - `200 OK` — Paginated prescriptions with line items.
  - `400 Bad Request` — `VALIDATION_ERROR`.
  - `401 Unauthorized` — `AUTHENTICATION_REQUIRED` / `TOKEN_EXPIRED`.
  - `403 Forbidden` — `ACCESS_DENIED` (`ADMIN` caller).

---

### 8.2 `POST /api/prescriptions`
- **Description:** Atomically creates a prescription header (`prescriptions`) and all medication line items (`prescription_items`) linked to an assigned consultation inside one `@Transactional` boundary.
- **Required Role:** `DOCTOR`
- **Authentication:** `Authorization: Bearer <accessToken>`
- **Request JSON Example:**
  ```json
  {
    "appointmentId": 304,
    "generalInstructions": "Monitor blood pressure every morning for 2 weeks.",
    "items": [
      {
        "medicationName": "Amlodipine",
        "dosage": "5 mg",
        "frequency": "Once daily",
        "duration": "30 days",
        "instructions": "Take in the morning with water"
      }
    ]
  }
  ```
- **Response JSON Example (`201 Created`):**
  ```json
  {
    "id": 41,
    "appointmentId": 304,
    "patientId": 55,
    "doctorId": 12,
    "status": "ACTIVE",
    "generalInstructions": "Monitor blood pressure every morning for 2 weeks.",
    "issuedAt": "2027-01-11T04:45:00Z",
    "items": [
      {
        "id": 112,
        "medicationName": "Amlodipine",
        "dosage": "5 mg",
        "frequency": "Once daily",
        "duration": "30 days",
        "instructions": "Take in the morning with water"
      }
    ]
  }
  ```
- **Validation Rules:**
  - `appointmentId`: required positive integer. (`patientId` / `doctorId` derived strictly server-side from appointment.)
  - `generalInstructions`: optional, max `2000` chars.
  - `items`: required, **`@NotEmpty` (min `1`, max `20` items)**.
  - Each item: `medicationName` (`1–150` chars), `dosage` (`1–80` chars), `frequency` (`1–80` chars), `duration` (`1–80` chars), `instructions` (optional, max `255` chars).
- **Authorization & Ownership Checks:**
  - Verifies `appointment.doctor.userId == currentUserId`; mismatch → `403 ACCESS_DENIED`.
  - Verifies `appointment.status IN ('CONFIRMED', 'COMPLETED')`; otherwise → `422 BUSINESS_RULE_VIOLATION`.
  - Composite FK `(appointment_id, patient_id, doctor_id)` enforces DB attribution integrity; transaction rolls back completely if any item insert fails.
- **HTTP Status Codes & Error Scenarios:**
  - `201 Created` — Prescription and all items persisted atomically.
  - `400 Bad Request` — `VALIDATION_ERROR` (empty `items`, missing dosage/duration).
  - `401 Unauthorized` — `AUTHENTICATION_REQUIRED` / `TOKEN_EXPIRED`.
  - `403 Forbidden` — `ACCESS_DENIED` (non-`DOCTOR` or not assigned to appointment).
  - `404 Not Found` — `RESOURCE_NOT_FOUND` (appointment missing).
  - `422 Unprocessable Entity` — `BUSINESS_RULE_VIOLATION` (appointment not `CONFIRMED`/`COMPLETED`).

---

## 9. Admin Module (Endpoints 18–19)

### 9.1 `GET /api/admin/users`
- **Description:** Lists and filters all platform user accounts (`PATIENT`, `DOCTOR`, `ADMIN`) with operational status metadata. **Never** returns `password_hash`, `allergies`, `reasonForVisit`, diagnoses, or medications.
- **Required Role:** `ADMIN`
- **Authentication:** `Authorization: Bearer <accessToken>`
- **Query Parameters:** `role` (optional `PATIENT` | `DOCTOR` | `ADMIN`), `isActive` (optional boolean), `approvalStatus` (optional `PENDING` | `APPROVED` | `REJECTED` | `SUSPENDED` — applies to doctors), `search` (optional name/email substring), `page` (`0`), `size` (`20`).
- **Request JSON Example:** None (`GET /api/admin/users?role=DOCTOR&approvalStatus=PENDING&page=0&size=20`).
- **Response JSON Example (`200 OK`):**
  ```json
  {
    "content": [
      {
        "userId": 102,
        "fullName": "Dr. Vikram Rao",
        "email": "vikram.rao@clinic.example",
        "phone": "+919822233344",
        "role": "DOCTOR",
        "isActive": true,
        "doctorProfileId": 15,
        "specialization": "Dermatology",
        "licenseNumber": "MCI-2023-99104",
        "approvalStatus": "PENDING",
        "createdAt": "2026-12-29T09:00:00Z"
      }
    ],
    "page": 0,
    "size": 20,
    "totalElements": 1,
    "totalPages": 1,
    "hasNext": false
  }
  ```
- **Validation Rules:** Valid enum query params; `size` `1–100`.
- **Authorization & Ownership Checks:** `@PreAuthorize("hasRole('ADMIN')")`. SQL projection explicitly excludes sensitive clinical tables/columns (`BR-11`).
- **HTTP Status Codes & Error Scenarios:**
  - `200 OK` — Paginated operational user list.
  - `400 Bad Request` — `VALIDATION_ERROR`.
  - `401 Unauthorized` — `AUTHENTICATION_REQUIRED` / `TOKEN_EXPIRED`.
  - `403 Forbidden` — `ACCESS_DENIED` (non-`ADMIN` caller).

---

### 9.2 `PATCH /api/admin/doctors/{id}/status`
- **Description:** Approves, rejects, or suspends a doctor account (`{id}` = `doctor_profiles.id`), recording `approved_by_admin_id` and `status_updated_at` (UTC). When `SUSPENDED` or `REJECTED`, the doctor is immediately hidden from `GET /api/doctors` and blocked from new bookings.
- **Required Role:** `ADMIN`
- **Authentication:** `Authorization: Bearer <accessToken>`
- **Request JSON Example:**
  ```json
  {
    "approvalStatus": "APPROVED"
  }
  ```
- **Response JSON Example (`200 OK`):**
  ```json
  {
    "doctorProfileId": 15,
    "userId": 102,
    "fullName": "Dr. Vikram Rao",
    "specialization": "Dermatology",
    "approvalStatus": "APPROVED",
    "approvedByAdminId": 1,
    "statusUpdatedAt": "2026-12-29T12:10:00Z"
  }
  ```
- **Validation Rules:** `approvalStatus` required enum (`APPROVED` | `REJECTED` | `SUSPENDED`). (`PENDING` is initial state only; cannot revert back to `PENDING`.)
- **Authorization & Ownership Checks:** `@PreAuthorize("hasRole('ADMIN')")`. `approvedByAdminId` is set strictly from `currentUserId` in the JWT.
  - **Mandatory Suspension Behavior:** When `approvalStatus == 'SUSPENDED'`, the service atomically sets `users.is_active = false` **and** revokes all active refresh tokens/sessions for that doctor (via optional `V2` `refresh_tokens` revocation and `is_active` re-check on refresh), blocking login with `403 ACCOUNT_INACTIVE` and hiding the doctor from search/booking immediately.
  - When `approvalStatus == 'APPROVED'`, `users.is_active` is ensured `true` (if previously pending; reactivating a suspended doctor requires an explicit Admin action).
- **HTTP Status Codes & Error Scenarios:**
  - `200 OK` — Doctor approval status updated.
  - `400 Bad Request` — `VALIDATION_ERROR` / `INVALID_STATE_TRANSITION` (e.g., setting `PENDING`).
  - `401 Unauthorized` — `AUTHENTICATION_REQUIRED` / `TOKEN_EXPIRED`.
  - `403 Forbidden` — `ACCESS_DENIED` (non-`ADMIN` caller).
  - `404 Not Found` — `RESOURCE_NOT_FOUND` (doctor profile missing).

---

## Appendix A — Supporting Read Endpoints Referenced in RTM *(Non-Core)*

The following **read-only helper endpoints** are already referenced in [README.md Section 13](../../README.md#13-api-architecture-overview) and [project-requirements.md RTM](../requirements/project-requirements.md#4-requirements-traceability-matrix-rtm) to support UI screens. They are kept **separate from the 19 core contracts** so MVP tracking stays exact:

| Endpoint | Role | Purpose & Security Rule |
| :--- | :--- | :--- |
| `GET /api/medical-records/patient/{patientId}` | `DOCTOR` | *(RTM `FR-REC-03`)* View historical records for a patient **only** if `EXISTS (appointment WHERE doctor.user_id = currentUserId AND patient_id = :patientId AND status IN ('CONFIRMED','COMPLETED'))`; else `403`. |
| `GET /api/doctors/{id}/availability` | Authenticated | Compute open bookable time slots for a given `?date=YYYY-MM-DD` (filters out `PENDING`/`CONFIRMED` appointments). |
| `GET /api/admin/analytics/summary` | `ADMIN` | *(RTM `FR-ADM-03`)* Aggregate counts only (`totalPatients`, `approvedDoctors`, `pendingDoctors`, `appointmentsByStatus`) — zero PHI. |
| `GET /api/prescriptions/{id}` | `PATIENT`, `DOCTOR` | Fetch single prescription detail; strictly checks patient ownership or authoring doctor. `ADMIN` denied (`403`). |
| `GET /api/admin/appointments` | `ADMIN` | Operational appointment list (IDs, names, date/time, status — excludes clinical `reasonForVisit`). |
