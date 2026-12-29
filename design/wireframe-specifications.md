# VitalSync — Wireframe & Responsive UI Specifications (All 8 Core Screens)

> **Companion Documents:** [figma-link.md](figma-link.md) | [README.md](../README.md) | [project-requirements.md](../docs/requirements/project-requirements.md) | [api-specification.md](../docs/api/api-specification.md)  
> **Phase:** Sprint 13 — Phase 4 (UI/UX Design & Figma Blueprint)  
> **Viewports Covered:** Desktop (`1440×900`), Tablet (`768×1024`), Mobile (`390×844`)  
> **Status:** Blueprint complete — ready for actual Figma frame creation (no fake screenshots generated).

---

## 1. Global Application Shell & Role-Based Navigation

All authenticated screens share a consistent **Healthcare SaaS App Shell** styled with Primary Navy (`#0F2942`), Clinical Teal (`#0D9488` / `#0F766E` for button text AA contrast), Canvas (`#F8FAFC`), and Surface (`#FFFFFF`).

### 1.1 Responsive Shell Structure
| Region | Desktop (`1440px`) | Tablet (`768px`) | Mobile (`390px`) |
| :--- | :--- | :--- | :--- |
| **Sidebar** | Fixed left (`240px`), Navy `#0F2942` BG, Brand logo top, nav items, Logout pinned bottom. | Collapsed slide-over drawer triggered by menu icon (`240px` overlay with backdrop). | Slide-over drawer triggered by hamburger icon in header; full-height scrollable. |
| **Top Header** | Sticky `64px`, White `#FFFFFF`, `1px` bottom border (`#E2E8F0`). Left: Page Title / Breadcrumb. Right: Role pill, User Avatar + Name + Profile link. | Sticky `64px`. Left: Hamburger + Page Title. Right: Role badge + Avatar menu. | Sticky `56px`. Left: Hamburger + Compact Title. Right: Avatar icon button. |
| **Main Content** | Fluid area with `32px` padding, max content width `1280px` centered, `24px` grid gap. | Fluid `24px` padding, `16px` grid gap. | Fluid `16px` padding, `12px` stacked gap; bottom spacer for safe area. |
| **Mobile Quick Bar** *(Patient Optional)* | Hidden | Hidden | Fixed bottom bar (`56px`) with 4 icons: *Dashboard*, *Book*, *Visits*, *Records*. |

### 1.2 Role-Based Sidebar Navigation Matrix
| Navigation Item | `PATIENT` | `DOCTOR` (`APPROVED`) | `DOCTOR` (`PENDING`) | `ADMIN` |
| :--- | :---: | :---: | :---: | :---: |
| Dashboard | `/patient/dashboard` | `/doctor/dashboard` | `/doctor/dashboard` *(Pending view)* | `/admin/dashboard` |
| Find & Book Doctor | `/patient/doctors` | — | — | — |
| My Appointments | `/patient/appointments` | `/doctor/appointments` | 🔒 Disabled (tooltip: *"Approval required"*) | — |
| Availability Schedule | — | `/doctor/availability` | 🔒 Disabled | — |
| Medical Records | `/patient/medical-records` | `/doctor/patients/:patientId/records` | 🔒 Disabled | ❌ Hidden (PHI boundary) |
| Prescriptions | `/patient/prescriptions` | `/doctor/prescriptions` | 🔒 Disabled | ❌ Hidden (PHI boundary) |
| Users Directory | — | — | — | `/admin/users` |
| Doctor Approvals | — | — | — | `/admin/doctors` |
| All Appointments (Ops) | — | — | — | `/admin/appointments` *(no PHI)* |
| Profile / Settings | `/patient/profile` | `/doctor/profile` | `/doctor/profile` *(Read/edit info)* | Account menu |

> **Suspended Doctor Rule:** Doctors with `approval_status = SUSPENDED` have `users.is_active = false` and active sessions revoked immediately—they **cannot** access any authenticated shell and are redirected to `/login` with an error banner.

---

## 2. Detailed Screen Specifications (8 Core Screens)

---

### Screen 1: Login and Registration
- **Routes:** `/login`, `/register`
- **Access:** Public (authenticated users auto-redirect to role dashboard).
- **APIs:** `POST /api/auth/login`, `POST /api/auth/register`

#### Desktop Layout (`1440px`)
```text
+----------------------------------+------------------------------------------+
|  LEFT BRAND PANEL (45% - #0F2942)|  RIGHT AUTH CARD PANEL (55% - #F8FAFC)   |
|  - VitalSync Logo + Tagline      |  +------------------------------------+  |
|  - Clean abstract healthcare     |  |  [Tab: Sign In | Create Account]   |  |
|    coordination illustration     |  |  Heading & helper text             |  |
|  - 3 short trust points          |  |  Form fields + Zod inline errors   |  |
|    (RBAC, Encrypted, Easy Book)  |  |  [Primary CTA Button]              |  |
|  - Bottom: "Capstone Prototype   |  |  Alert Banner (if 401/403 error)   |  |
|    — Not a certified EHR"        |  +------------------------------------+  |
+----------------------------------+------------------------------------------+
```
- **Sidebar / Header:** None (clean standalone auth canvas).
- **Login Form Fields:** Email (`type=email`), Password (with show/hide eye icon), `Sign In` CTA (`#0F766E`).
- **Registration Form Fields:**
  - Account Type Segmented Control: **`Patient` (default)** | **`Doctor`** *(No `Admin` option ever shown!)*.
  - Common fields: Full Name, Email, Phone (optional, E.164 hint), Password (live strength checklist: 8+ chars, upper/lower/number/special).
  - Conditional **Doctor** fields (shown smoothly when `Doctor` selected): Specialization, Medical License Number, Years of Experience, Consultation Fee (`DECIMAL` 2-decimal input), plus inline info callout: *"New doctor accounts require Admin approval before accepting appointments."*
- **States:**
  - *Loading:* Disabled button with spinner (`Signing in...`).
  - *Validation Error:* Red `#DC2626` border + inline field error mapped from Zod / backend `fieldErrors`.
  - *Invalid Credentials (`401`):* Generic red alert banner: *"Invalid email or password."* (no user enumeration).
  - *Suspended / Inactive (`403 ACCOUNT_INACTIVE`):* Clear red alert banner: *"Your account has been deactivated or suspended. Please contact clinic administration."*
- **Responsive Behavior:**
  - *Tablet (`768px`):* Centered card (`max-width: 480px`), compact navy top brand strip replaces split panel.
  - *Mobile (`390px`):* Full-width stacked form (`16px` padding), brand logo header, `44px+` touch inputs and buttons.

---

### Screen 2: Patient Dashboard
- **Route:** `/patient/dashboard`
- **Access:** `PATIENT` only (strictly own data via JWT).
- **APIs:** `GET /api/patients/me`, `GET /api/appointments/my`, `GET /api/prescriptions/my`, `GET /api/medical-records/my`

#### Desktop Layout (`1440px`)
```text
+------------+------------------------------------------------------------+
|  Sidebar   | Header: "Welcome back, Aarav"       [PATIENT] [Avatar]     |
|  (240px)   +------------------------------------------------------------+
|            | [Quick Action Bar: Book New Appointment CTA (#0F766E)]     |
|            | +------------+ +------------+ +------------+ +-----------+ |
|            | | Upcoming   | | Pending    | | Active Rx  | | Records   | |
|            | | Visits (2) | | Requests(1)| | (1)        | | Count (4) | |
|            | +------------+ +------------+ +------------+ +-----------+ |
|            | +---------------------------------+ +--------------------+ |
|            | | Upcoming Appointments (List)    | | Recent Prescriptions| |
|            | | Doctor | Date/Time | Status     | | Med | Doctor | View | |
|            | | [View All ->]                   | | [View All ->]       | |
|            | +---------------------------------+ +--------------------+ |
+------------+------------------------------------------------------------+
```
- **Cards & Tables:** 4 KPI summary cards (tabular numbers + Lucide icons in `#0D9488` soft tint circle). Upcoming Appointments card shows next 3 visits with status badges, `Cancel` action, and `View All`. Recent Prescriptions card links straight to `/patient/prescriptions/:id`.
- **Empty State:** For brand-new patients: friendly card *"No upcoming appointments yet"* with primary CTA **`Book Your First Appointment`**.
- **Loading State:** 4 KPI shimmer skeletons + 3 list row skeletons.
- **Error State:** Non-blocking inline alert banner with **`Retry`** button (per widget, never blank page).
- **Responsive Behavior:**
  - *Tablet (`768px`):* 2×2 KPI grid; stacked Appointments then Prescriptions cards.
  - *Mobile (`390px`):* 2×2 compact KPI cards (or 1-col stack below `360px`), full-width **`Book Appointment`** CTA, single-column visit cards, optional bottom quick-nav bar.

---

### Screen 3: Doctor Dashboard
- **Route:** `/doctor/dashboard`
- **Access:** `DOCTOR` (`APPROVED` active view **AND** `PENDING` Approval restricted view).
- **APIs:** `GET /api/appointments/my`, `PUT /api/doctors/me/availability` *(blocked when `PENDING`)*

#### State A: `APPROVED` & Active Doctor (Desktop `1440px`)
```text
+------------+------------------------------------------------------------+
|  Sidebar   | Header: "Dr. Priya Nair — Cardiology" [DOCTOR] [Avatar]    |
|  (240px)   +------------------------------------------------------------+
|            | +------------+ +------------+ +------------+ +-----------+ |
|            | | Today's    | | Pending    | | Completed  | | Weekly    | |
|            | | Visits (5) | | Requests(3)| | Month (28) | | Slots(40) | |
|            | +------------+ +------------+ +------------+ +-----------+ |
|            | +---------------------------------+ +--------------------+ |
|            | | Pending Appointment Requests    | | Today's Schedule   | |
|            | | Patient | Slot | Reason         | | 09:30 Aarav Mehta  | |
|            | | [Approve] [Reject]              | | [Start / Record]   | |
|            | +---------------------------------+ +--------------------+ |
|            | Quick Links: [Manage Weekly Availability] [View Rx List]   |
+------------+------------------------------------------------------------+
```
- **Actions:** Inline **`Approve`** (`#0F766E`) and **`Reject`** (outline destructive) on `PENDING` items (opens optional reason modal on Reject). **`Open Chart / Add Note`** links to authorized records **only** for `CONFIRMED`/`COMPLETED` visits.
- **Empty State:** *"No pending requests right now — your queue is clear!"*

#### State B: `PENDING` Approval Doctor Dashboard *(Final Decision #1 & #2)*
```text
+------------+------------------------------------------------------------+
|  Sidebar   | Header: "Dr. Vikram Rao — Dermatology" [PENDING] [Avatar]  |
|  (240px)   +------------------------------------------------------------+
|  Dashboard | +--------------------------------------------------------+ |
|  Appts 🔒  | | ⚠ AMBER BANNER (#FEF3C7 / #92400E)                     | |
|  Avail 🔒  | | Account Pending Administrator Approval                 | |
|  Recs  🔒  | | You can review your profile details below, but         | |
|  Rx    🔒  | | scheduling, appointments, and clinical tools are       | |
|  Profile   | | locked until your credentials are verified.            | |
|            | +--------------------------------------------------------+ |
|            | +--------------------------------------------------------+ |
|            | | Onboarding Summary Card (Read-only Verification Status)| |
|            | | License: MCI-2023-99104 | Specialty: Dermatology       | |
|            | | Fee: ₹800.00 | Status Badge: [Pending Approval]        | |
|            | +--------------------------------------------------------+ |
+------------+------------------------------------------------------------+
```
- **Strict Enforcement:** Locked nav items show a subtle lock icon and are non-clickable; all clinical widgets and mutation buttons are hidden/omitted. *(If an Admin subsequently suspends the account, active sessions are revoked and the doctor is forced back to `/login`.)*
- **Loading / Error States:** KPI & queue skeletons; API retry banner.
- **Responsive Behavior:**
  - *Tablet (`768px`):* 2×2 KPI grid; stacked Request Queue + Today's Schedule.
  - *Mobile (`390px`):* Full-width Approve/Reject button pair inside each request card (`44px` height); Pending Approval banner wraps cleanly above onboarding summary card.

---

### Screen 4: Appointment Booking
- **Routes:** `/patient/doctors` (Directory), `/patient/doctors/:id/book` (Slot Selection & Confirm)
- **Access:** `PATIENT` only (lists **`APPROVED` & active** doctors exclusively).
- **APIs:** `GET /api/doctors`, `GET /api/doctors/{id}`, `GET /api/doctors/{id}/availability` *(helper)*, `POST /api/appointments`

#### Step 1: Doctor Directory (`/patient/doctors`)
- **Search & Filter Bar:** Name search input + Specialization dropdown (`Cardiology`, `Dermatology`, `General Medicine`, etc.) + Sort dropdown (`Name`, `Fee: Low→High`, `Experience`).
- **Doctor Grid Cards:** 3-column grid (Desktop), 2-col (Tablet), 1-col (Mobile). Each card shows: Name, Specialization pill, Experience (`8 yrs`), Consultation Fee (`₹800.00`), short bio excerpt (2 lines), **`View & Book Slot`** button. *(Never shows doctor email/phone.)*

#### Step 2: Doctor Profile & Slot Picker (`/patient/doctors/:id/book` — Desktop `1440px`)
```text
+------------+------------------------------------------------------------+
|  Sidebar   | Header: "← Back to Doctors  /  Book Appointment"           |
|            +------------------------------------------------------------+
|            | +-------------------------------+ +----------------------+ |
|            | | Doctor Header Card            | | Booking Summary      | |
|            | | Dr. Priya Nair | Cardiology   | | Date: 11 Jan 2027    | |
|            | | License • Exp • Fee: ₹800.00  | | Time: 09:30 - 10:00  | |
|            | +-------------------------------+ | TZ: Asia/Kolkata     | |
|            | | Select Date [Date Picker]     | | Reason (textarea):   | |
|            | | Available Slots (Pill Grid):  | | [optional, max 500]  | |
|            | | [09:00] [09:30*] [10:00] ...  | |                      | |
|            | | (*selected teal / grey=taken) | | [Confirm Booking]    | |
|            | +-------------------------------+ +----------------------+ |
+------------+------------------------------------------------------------+
```
- **Validation & Concurrency Handling:** Past dates disabled; booked slots greyed out; `endTime` displayed as computed server-side (`30 min` window). If another patient books the slot concurrently (`409 SLOT_ALREADY_BOOKED`), show clear toast/banner *"This slot was just booked. Please pick another time."* and refresh available slots immediately.
- **Empty State:** *"No doctors match your search."* (with `Clear Filters`) / *"No open slots on this date — try another day."*
- **Loading / Error States:** Doctor card skeletons + slot pill shimmer; inline error with retry.
- **Responsive Behavior:**
  - *Tablet (`768px`):* Summary panel stacks beneath Slot Picker.
  - *Mobile (`390px`):* 3-column pill grid for slots (`44px` height), sticky bottom bar showing selected slot + **`Confirm Booking`** button.

---

### Screen 5: Appointment Management
- **Routes:** `/patient/appointments`, `/doctor/appointments`, `/admin/appointments`
- **Access:** Role-scoped views:
  - `PATIENT` → Own appointments (`GET /api/appointments/my`, `PATCH .../cancel`)
  - `DOCTOR` (`APPROVED`) → Assigned appointments (`GET /api/appointments/my`, `PATCH .../status`, `PATCH .../cancel`)
  - `ADMIN` → Operational overview (`GET /api/admin/appointments` helper, `PATCH .../cancel`) — **excludes clinical `reasonForVisit`**!

#### Desktop Layout (`1440px`)
```text
+------------+------------------------------------------------------------+
|  Sidebar   | Header: "Appointments"            [+ Book Appointment (P)] |
|            +------------------------------------------------------------+
|            | Filter Bar: [Tabs: All | Pending | Confirmed | Completed | |
|            |              Cancelled]  [Date Range]  [Search]            |
|            | +--------------------------------------------------------+ |
|            | | Data Table (Desktop)                                   | |
|            | | Counterparty | Date & Time | Reason* | Status | Actions| |
|            | | ... (*hidden for ADMIN)                                | |
|            | +--------------------------------------------------------+ |
|            | Pagination: Showing 1-20 of 42          [< Prev] [Next >]  |
+------------+------------------------------------------------------------+
```
- **Action Buttons & Modals (Optimistic lock `version` included in payload):**
  - `DOCTOR`: `Approve` (`PENDING → CONFIRMED`), `Reject` (`PENDING → REJECTED` modal w/ reason), `Mark Completed` (`CONFIRMED → COMPLETED`), `Cancel`, `Add Record / Rx` (only `CONFIRMED`/`COMPLETED`).
  - `PATIENT`: `Cancel` (`PENDING`/`CONFIRMED` modal w/ optional reason).
  - `ADMIN`: `Cancel` (policy override modal w/ reason).
- **Conflict Handling (`409 CONCURRENT_MODIFICATION`):** Toast *"This appointment was updated elsewhere. Refreshing latest status."* and auto-refetch row.
- **Empty / Loading / Error States:** Filter-aware empty state (`Reset Filters`), table row shimmer skeletons, inline fetch error with retry.
- **Responsive Behavior:**
  - *Tablet (`768px`):* Horizontal-scroll safe table with hidden secondary columns (`Reason` folds into row sub-line).
  - *Mobile (`390px`):* **Table converts cleanly to stacked Appointment Cards** showing Counterparty, Date/Time, Status Badge, and full-width action buttons (`44px`). Filter tabs scroll horizontally.

---

### Screen 6: Medical Records
- **Routes:** `/patient/medical-records` (Patient read-only), `/doctor/patients/:patientId/records` (Doctor authorized view + create)
- **Access:**
  - `PATIENT`: Own records **only** (`GET /api/medical-records/my`) — strictly read-only.
  - `DOCTOR` (`APPROVED`): Only when assigned appointment is **`CONFIRMED` or `COMPLETED`** (`GET /api/medical-records/patient/{patientId}` helper, `POST /api/medical-records`).
  - `ADMIN`: **Blocked (`403` Access Denied screen).**

#### Desktop Layout (`1440px`)
```text
+------------+------------------------------------------------------------+
|  Sidebar   | Header: "Medical Records"  [+ Add Consultation Note (Doc)] |
|            +------------------------------------------------------------+
|            | (Doctor view only: Patient Summary Strip — Name, Blood Grp,|
|            |  Allergies badge in soft red/amber tint!)                  |
|            | +--------------------------------------------------------+ |
|            | | Chronological Timeline Cards (newest first)            | |
|            | | [11 Jan 2027] • Dr. Priya Nair (Cardiology) • Appt #304| |
|            | | Chief Complaint: Mild intermittent headache & high BP  | |
|            | | Diagnosis: Stage 1 Essential Hypertension              | |
|            | | Clinical Notes: (expand/collapse if long)              | |
|            | | Treatment Plan: Low-sodium diet, daily BP log...       | |
|            | | Follow-up: 11 Feb 2027       [View Linked Prescription]| |
|            | +--------------------------------------------------------+ |
+------------+------------------------------------------------------------+
```
- **Doctor "Add Consultation Note" Modal/Drawer Form (`POST /api/medical-records`):**
  - Linked Appointment (pre-selected read-only `appointmentId` from active `CONFIRMED`/`COMPLETED` visit — **no free-text `patientId` input!**).
  - Fields: Chief Complaint (req, 2–255), Diagnosis (req, 2–255), Clinical Notes (textarea), Treatment Plan (textarea), Follow-up Date (optional, `>= appointmentDate`).
  - Buttons: `Cancel` | `Save Record` (`#0F766E`).
- **Empty State:** *"No medical records yet. Consultation notes added by your doctor will appear here."*
- **Loading / Error States:** Timeline card skeletons; `403` unauthorized banner if a doctor navigates to a patient ID without an active/completed relationship.
- **Responsive Behavior:**
  - *Tablet & Mobile (`768px` / `390px`):* Single-column stacked timeline cards, metadata wraps into 2 neat rows; Doctor "Add Record" opens as a full-screen slide-up sheet on Mobile (`390px`) for comfortable typing.

---

### Screen 7: Prescription Details
- **Routes:**
  - Patient: `/patient/prescriptions` (List), `/patient/prescriptions/:id` (Detail)
  - Doctor: `/doctor/prescriptions` (List), `/doctor/prescriptions/new?appointmentId=:id` (Create), `/doctor/prescriptions/:id` (Detail)
- **Access:** Owning `PATIENT` or authoring `DOCTOR` (`APPROVED`). **`ADMIN` denied (`403`).**
- **APIs:** `GET /api/prescriptions/my`, `GET /api/prescriptions/{id}` *(helper)*, `POST /api/prescriptions`

#### View Mode: Prescription Detail (`/prescriptions/:id` — Desktop `1440px`)
```text
+------------+------------------------------------------------------------+
|  Sidebar   | Header: "Prescription #41"           [Print / Save PDF P1] |
|            +------------------------------------------------------------+
|            | +--------------------------------------------------------+ |
|            | | VitalSync e-Prescription Header           [ACTIVE]     | |
|            | | Dr. Priya Nair (Cardiology, MCI-2021-88421)            | |
|            | | Patient: Aarav Mehta | Appt #304 | Issued: 11 Jan 2027 | |
|            | +--------------------------------------------------------+ |
|            | | Medications Table                                      | |
|            | | Medication | Dosage | Frequency | Duration | Notes     | |
|            | | Amlodipine | 5 mg   | Once daily| 30 days  | Morning...| |
|            | +--------------------------------------------------------+ |
|            | | General Instructions: Monitor BP daily for 2 weeks.    | |
|            | | Disclaimer: Digital capstone prototype prescription.   | |
|            | +--------------------------------------------------------+ |
+------------+------------------------------------------------------------+
```

#### Create Mode: Doctor Prescription Builder (`/doctor/prescriptions/new`)
- Pre-bound to verified `appointmentId` (`CONFIRMED` or `COMPLETED`).
- Dynamic repeatable **Medication Item Rows** (min `1`, max `20`): Medication Name, Dosage, Frequency, Duration, Instructions, plus Remove Row icon button (disabled when only 1 row left).
- **`+ Add Medication`** secondary outline button; General Instructions textarea; **`Issue Prescription`** primary CTA (`#0F766E`).
- **Validation:** Rejects empty item list (`@NotEmpty`) and highlights missing fields inline before submit.
- **Empty / Loading / Error States:** List empty state (*"No prescriptions issued yet"*), structured header + table skeletons, `403`/`404` clean error state.
- **Responsive Behavior:**
  - *Tablet (`768px`):* Detail table stays compact; Create form places Dosage/Frequency/Duration in 2-col row.
  - *Mobile (`390px`):* Medications table converts into **clean bordered Medication Cards** (Medication name bold + Dosage/Frequency/Duration grid + Instructions subtext). Create mode stacks each medication item inside its own collapsible card with full-width **`+ Add Medication`** and **`Issue Prescription`** buttons. Print CSS (`@media print`) hides sidebar/header cleanly (P1).

---

### Screen 8: Admin Dashboard
- **Routes:** `/admin/dashboard` (KPIs & Pending Queue), `/admin/users` (User Directory), `/admin/doctors` (Approval Queue)
- **Access:** `ADMIN` only. **Zero raw clinical PHI displayed anywhere** (`allergies`, `reasonForVisit`, diagnoses, and medications strictly excluded!).
- **APIs:** `GET /api/admin/analytics/summary` *(helper)*, `GET /api/admin/users`, `PATCH /api/admin/doctors/{id}/status`

#### Desktop Layout (`1440px`)
```text
+------------+------------------------------------------------------------+
|  Sidebar   | Header: "Operations Dashboard"        [ADMIN] [Avatar]     |
|            +------------------------------------------------------------+
|            | +------------+ +------------+ +------------+ +-----------+ |
|            | | Total      | | Approved   | | Pending    | | Total     | |
|            | | Patients   | | Doctors    | | Approvals  | | Appts     | |
|            | +------------+ +------------+ +------------+ +-----------+ |
|            | +---------------------------------+ +--------------------+ |
|            | | Pending Doctor Approvals Queue  | | Appointments by    | |
|            | | Name | Specialty | License      | | Status (Bar Chart) | |
|            | | [Approve] [Reject]              | | (Aggregate only)   | |
|            | +---------------------------------+ +--------------------+ |
|            | +--------------------------------------------------------+ |
|            | | Users Directory (Search + Role/Status Filters)         | |
|            | | Name | Email | Role | Account | Approval | Actions     | |
|            | | Dr. Priya Nair | ... | DOCTOR | Active | Approved| ... | |
|            | +--------------------------------------------------------+ |
+------------+------------------------------------------------------------+
```
- **Modals & Destructive Guardrails:**
  - **`Approve` Doctor:** Confirmation modal → sets `approval_status = APPROVED`.
  - **`Reject` Doctor:** Confirmation modal → sets `approval_status = REJECTED`.
  - **`Suspend` Doctor:** High-visibility destructive modal (`#DC2626`) explicitly warning: *"Suspending this doctor will set their account inactive (`is_active = false`), revoke active sessions immediately, and hide them from patient bookings."*
- **No PHI Check:** Table columns contain **strictly** Name, Email, Phone, Role, Active status, Specialization, License Number, Approval Status, Created Date.
- **Empty / Loading / Error States:** Empty pending queue (*"All doctor applications reviewed"*), 4 KPI + chart + table skeletons, error banner with retry.
- **Responsive Behavior:**
  - *Tablet (`768px`):* 2×2 KPI grid; stacked Approval Queue + Chart; scrollable User Directory table.
  - *Mobile (`390px`):* 2×2 KPI cards, simple horizontal bar counts replacing wide chart, User Directory & Approval Queue convert to **User Cards** with full-width action buttons.

---

## 3. End-to-End Prototype Navigation Flows

```text
Login (/login)
 ├── PATIENT ──► Patient Dashboard ──► Doctor Search ──► Slot Picker ──► Appointments
 │                                                                          └──► Medical Records ──► Prescription Detail
 ├── DOCTOR (APPROVED) ──► Doctor Dashboard ──► Appointments (Approve/Reject/Complete)
 │                                                  ├──► Add Medical Record
 │                                                  └──► Create Prescription ──► Prescription Detail
 ├── DOCTOR (PENDING) ──► Doctor Dashboard [Pending Approval Banner + Locked Nav] ──► Profile (View/Edit)
 ├── DOCTOR (SUSPENDED) ──► Blocked at /login ("Account suspended" banner; active sessions revoked)
 └── ADMIN ──► Admin Dashboard ──► Pending Approvals Queue ──► Approve / Reject / Suspend Modal
                               └──► Users Directory (No PHI)
```

---

## 4. Accessibility & Usability Checklist

- [x] **Color Contrast:** All text/background pairs verified against WCAG 2.1 AA (`#0F766E` recommended for 14px white button text over `#0D9488`).
- [x] **Keyboard Navigation:** All forms, dialogs, dropdowns, and tables built on Radix UI / Shadcn primitives (focus trap in modals, `Escape` closes drawers, visible teal focus ring).
- [x] **Touch Targets:** Minimum `44×44px` on Mobile/Tablet buttons, slot pills, and nav items.
- [x] **Color-Independence:** Status badges always combine **color + text + Lucide icon** (never color alone).
- [x] **PHI Privacy Safeguards:** Zero clinical fields on Admin wireframes; zero email/phone leaked on public doctor booking cards; explicit `PENDING` and `SUSPENDED` UX states.
- [x] **Prototype Notice:** Subtle footer caption in auth screen & prescription print view reminding evaluators this is a Sprint 13/capstone prototype.
