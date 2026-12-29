# VitalSync — Figma Design Link & Design System Guide

> **Companion Documents:** [README.md](../README.md) | [project-requirements.md](../docs/requirements/project-requirements.md) | [wireframe-specifications.md](wireframe-specifications.md) | [api-specification.md](../docs/api/api-specification.md)  
> **Phase:** Sprint 13 — Phase 4 (UI/UX Design & Figma Blueprint)  
> **Design Status:** ⏳ **Figma File Not Yet Created** — *This guide provides exact instructions and tokens for building the actual Figma file before final submission.*  
> **Important:** *No public Figma URL or screenshots exist yet. Do **not** submit a placeholder or fabricated link as a completed design.*

---

## 1. Project Information & Figma Link Placeholder

| Field | Value |
| :--- | :--- |
| **Project Name** | VitalSync — Enterprise Healthcare Management & EHR System |
| **Repository** | `prodesk-capstone-VitalSync` |
| **Design Aesthetic** | Clean, low-clutter Enterprise Healthcare SaaS (Light Theme) |
| **Typography** | `Inter` (Google Fonts / Figma standard sans-serif) |
| **Primary Viewports** | Desktop (`1440px`), Tablet (`768px`), Mobile (`390px`) |
| **Core Screens Targeted** | All **8** core screens documented in [wireframe-specifications.md](wireframe-specifications.md) |
| **Public Figma URL** | `[PENDING — Replace with real Figma Share URL (Anyone with link → Can view)]` |
| **Figma File Name Convention** | `VitalSync-EHR-Sprint13-Blueprint` |
| **Last Updated** | 2026-12-29 |

---

## 2. Finalized Business & Access Rules Reflected in UI

These five product rules **must** be visible in the Figma wireframes and prototype flows:

1. **Pending Doctor Login:** Doctors with `approval_status = PENDING` **can** log in and land on a restricted **Pending Approval** dashboard view.
2. **Pending Doctor Restrictions:** Pending doctors **cannot** configure availability, manage appointments, view patient records, or write prescriptions (clinical navigation items are disabled/hidden and guarded by banner copy).
3. **Suspended Doctor Deactivation:** Suspending a doctor sets `approval_status = SUSPENDED` **and** `users.is_active = false`, revoking active sessions and blocking login with an *"Account Suspended"* error message on `/login`.
4. **Approved & Active Gate:** Only doctors with `approval_status = APPROVED` **and** `users.is_active = true` appear in Patient Doctor Search and can accept appointments or access authorized clinical workflows.
5. **Strict Patient Privacy:** Patients access **only** their own appointments, medical records, and prescriptions. Admin screens show operational account metadata only—**never** raw diagnoses, allergies, `reasonForVisit`, or prescription medications.

---

## 3. Design System Tokens

### 3.1 Color Palette & WCAG 2.1 AA Contrast Notes

| Token Name | Hex | Tailwind Equivalent | Usage | Contrast / Accessibility Note |
| :--- | :---: | :--- | :--- | :--- |
| **Primary Navy** | `#0F2942` | Custom (`navy-900`) | Sidebar background, primary brand headings, high-emphasis headers | White text on `#0F2942`: **~14.9:1 (AAA)** |
| **Clinical Teal** | `#0D9488` | `teal-600` | Accent icons, active nav borders, focus rings, brand marks, chart series | **AA Caution:** `#FFFFFF` text on `#0D9488` is **~3.7:1** (passes large text/icons ≥ 3:1). For **14px normal button text**, use **`#0F766E` (`teal-700`, ~5.5:1)** or dark navy text on tinted teal surfaces! |
| **Background** | `#F8FAFC` | `slate-50` | Global app canvas behind cards | Soft neutral contrast against `#FFFFFF` cards |
| **Surface** | `#FFFFFF` | `white` | Cards, tables, modals, top header, form containers | Clean clinical elevation with `1px solid #E2E8F0` border |
| **Border / Divider** | `#E2E8F0` | `slate-200` | Subtle card outlines, table row dividers, input borders | Crisp separation without heavy visual clutter |
| **Primary Text** | `#172B3A` | Custom (`ink-900`) | Body text, table values, card KPIs | On `#FFFFFF`: **~14.7:1 (AAA)**; on `#F8FAFC`: **~14.1:1 (AAA)** |
| **Secondary Text** | `#64748B` | `slate-500` | Labels, metadata, timestamps, helper text | On `#FFFFFF`: **~4.76:1 (AA)**; avoid lighter grays for readable body copy |
| **Success** | `#16A34A` | `green-600` | Icons, borders, positive KPI accents (`CONFIRMED`, `APPROVED`, `ACTIVE`) | Badge pair: BG `#DCFCE7` + Text `#166534` (**~7.1:1 AAA**) |
| **Warning** | `#D97706` | `amber-600` | Pending alerts, caution banners (`PENDING`, `PENDING APPROVAL`) | Badge pair: BG `#FEF3C7` + Text `#92400E` (**~7.2:1 AAA**) |
| **Error / Destructive** | `#DC2626` | `red-600` | Validation errors, destructive CTAs (`REJECTED`, `CANCELLED`, `SUSPENDED`) | Badge pair: BG `#FEE2E2` + Text `#991B1B` (**~7.3:1 AAA**) |

### 3.2 Semantic Status Badge Mapping
| Domain Enum | Badge Text | Surface BG | Text Color | Icon (Lucide) |
| :--- | :--- | :---: | :---: | :--- |
| `PENDING` (Appointment / Doctor) | `Pending` / `Pending Approval` | `#FEF3C7` | `#92400E` | `Clock` |
| `CONFIRMED` / `APPROVED` / `ACTIVE` | `Confirmed` / `Approved` / `Active` | `#DCFCE7` | `#166534` | `CheckCircle2` |
| `COMPLETED` | `Completed` | `#E0F2FE` | `#075985` | `BadgeCheck` |
| `REJECTED` / `SUSPENDED` / `CANCELLED` | `Rejected` / `Suspended` / `Cancelled` | `#FEE2E2` | `#991B1B` | `XCircle` / `Ban` |

### 3.3 Typography Scale (`Inter`)

| Style Name | Font Size | Line Height | Weight | Letter Spacing | Usage |
| :--- | :---: | :---: | :---: | :---: | :--- |
| `Display / H1` | `28px` | `36px` | `700 (Bold)` | `-0.02em` | Page titles (Desktop) |
| `H1 Mobile` | `22px` | `30px` | `700 (Bold)` | `-0.01em` | Page titles (Mobile) |
| `H2 / Section` | `20px` | `28px` | `600 (SemiBold)` | `-0.01em` | Section headers, modal titles |
| `H3 / Card Title` | `16px` | `24px` | `600 (SemiBold)` | `0` | Card headings, drawer titles |
| `KPI Number` | `28px–32px` | `36px` | `700 (Bold)` | `-0.02em` | Dashboard metric values (`tabular-nums`) |
| `Body / Regular` | `14px` | `22px` | `400 (Regular)` | `0` | Paragraphs, table cells, inputs |
| `Body / Medium` | `14px` | `20px` | `500 (Medium)` | `0` | Buttons, nav links, form labels |
| `Caption / Meta` | `12px` | `16px` | `500 (Medium)` | `0.01em` | Badges, helper text, timestamps |
| `Minimum Text Size` | `12px` | — | — | — | Never render clinical text below `12px` |

### 3.4 Spacing, Grid, Radius & Elevation
- **Spacing Unit:** `4px` base grid (`4, 8, 12, 16, 20, 24, 32, 40, 48px`).
- **Layout Padding:**
  - Desktop (`1440px`): Sidebar `240px`, Header `64px`, Content padding `32px`, Card gap `24px`.
  - Tablet (`768px`): Header `64px`, Drawer sidebar (or `72px` icon rail), Content padding `24px`, Card gap `16px`.
  - Mobile (`390px`): Header `56px`, Content padding `16px`, Card gap `12px`.
- **Border Radius:** Cards `12px`, Buttons/Inputs `8px`, Modals `16px`, Status Badges `9999px` (pill).
- **Elevation (Subtle Clinical Shadows):**
  - `shadow-sm` (cards): `0 1px 2px rgba(15, 41, 66, 0.05)` + `1px solid #E2E8F0`.
  - `shadow-md` (dropdowns/popovers): `0 4px 12px rgba(15, 41, 66, 0.08)`.
  - `shadow-lg` (modals/drawers): `0 12px 32px rgba(15, 41, 66, 0.14)`.
- **Touch Targets:** Minimum **`44×44px`** interactive target size on Tablet & Mobile.

---

## 4. Practical Figma Creation Guide

### 4.1 Recommended Figma Page Structure
Create **5 clean pages** inside `VitalSync-EHR-Sprint13-Blueprint`:
1. **`00_Cover & Overview`** — Title card, version, role legend, Sprint 13 prototype disclaimer, changelog.
2. **`01_Design System`** — Color styles, Typography styles, Spacing & Radius guide, Elevation swatches, Core Components & Variants.
3. **`02_Desktop (1440px)`** — All **8 core screens** at `1440×900` (+ extra frame for Doctor **Pending Approval** state!).
4. **`03_Tablet (768px)`** — Key adapted screens at `768×1024` (Dashboards, Booking, Appointments, Admin).
5. **`04_Mobile (390px)`** — All **8 core screens** (or minimum core journeys) at `390×844` showing card fallbacks, drawer nav, and bottom-bar CTAs.

### 4.2 Local Styles & Variables Setup
- Create Figma **Color Variables** (`bg/canvas`, `bg/surface`, `brand/navy`, `brand/teal`, `brand/teal-dark`, `text/primary`, `text/secondary`, `status/success-*`, `status/warning-*`, `status/error-*`, `border/subtle`).
- Create Figma **Text Styles** matching Section 3.3 (`Inter` family).
- Import **Lucide Icons** via the official Lucide Figma plugin (`stroke-width: 1.75px`, sizes `16px`, `20px`, `24px`).

### 4.3 Reusable Components & Variants Checklist
| Component | Required Variants |
| :--- | :--- |
| `Button` | `variant`: Primary (`#0F766E` / `#0F2942`), Secondary (Outline), Ghost, Destructive (`#DC2626`) × `state`: Default, Hover, Disabled, Loading × `size`: `sm`, `md`, `lg` |
| `Input / Textarea` | Default, Focus (`#0D9488` ring), Error (`#DC2626` border + helper), Disabled, Password-toggle |
| `Select / Dropdown` | Closed, Open, Error, Disabled |
| `StatusBadge` | `PENDING`, `CONFIRMED`, `COMPLETED`, `REJECTED`, `CANCELLED`, `APPROVED`, `SUSPENDED`, `ACTIVE` |
| `KpiCard` | Default (Label, Number, Delta/Subtext, Icon), Loading (Skeleton) |
| `SidebarNavItem` | Default, Active (`#0D9488` left accent), Hover, Disabled (for `PENDING` doctor locked items!) |
| `AppShell` | Desktop (`1440px` expanded sidebar), Tablet (`768px` drawer), Mobile (`390px` top bar + drawer) |
| `DataTableRow` | Header, Default, Hover, Empty-state container, Mobile Card variant |
| `ModalDialog` | Confirmation (Approve/Cancel/Suspend), Form Modal (Medical Record / Status Reason) |
| `ToastNotification` | Success, Warning, Error, Info |
| `AlertBanner` | Pending Doctor Warning Banner (`#FEF3C7`), Error Load Banner (`#FEE2E2`) |
| `EmptyState` | Icon + Title + Short explanation + Optional primary CTA |
| `LoadingSkeleton` | Card Skeleton, Table Row Skeleton, Form Skeleton |

### 4.4 Auto Layout & Prototyping Rules
- Use **Auto Layout** on every frame, card, sidebar, table row, form group, and modal (`Fill container` / `Hug contents` so Desktop→Tablet→Mobile resizing is effortless).
- Use **Constraints** (`Left & Right`, `Top`) for sticky headers and fixed sidebars.
- Wire **Prototype Connections** (Figma `Prototype` tab) for the 3 core role flows:
  - **Patient Flow:** Login → Patient Dashboard → Appointment Booking → Select Slot → Appointment Management → Medical Records → Prescription Details.
  - **Doctor Flow (Approved):** Login → Doctor Dashboard → Approve Request → Medical Records → Create Prescription → Prescription Details.
  - **Doctor Flow (Pending):** Login → Doctor Dashboard *(Pending Approval Banner + Disabled Nav)*.
  - **Admin Flow:** Login → Admin Dashboard → Filter Pending Doctors → Approve/Suspend Confirmation Modal.

---

## 5. Required Viewport & Screen Coverage Checklist

> Sprint 13 requires a minimum of **3 core viewports**. Target all **8 screens** where practical; mark actual checkboxes **only after** frames are created in Figma.

| # | Core Screen | Desktop (`1440px`) | Tablet (`768px`) | Mobile (`390px`) | Extra State Needed |
| :---: | :--- | :---: | :---: | :---: | :--- |
| 1 | Login & Registration | ☐ | ☐ | ☐ | Suspended account error alert |
| 2 | Patient Dashboard | ☐ | ☐ | ☐ | Empty (new patient) & loading |
| 3 | Doctor Dashboard | ☐ | ☐ | ☐ | **`PENDING` Approval Dashboard** |
| 4 | Appointment Booking | ☐ | ☐ | ☐ | Slot conflict (`409`) alert |
| 5 | Appointment Management | ☐ | ☐ | ☐ | Role variants + Cancel modal |
| 6 | Medical Records | ☐ | ☐ | ☐ | Patient read-only vs Doctor write |
| 7 | Prescription Details | ☐ | ☐ | ☐ | View mode + Doctor create form |
| 8 | Admin Dashboard | ☐ | ☐ | ☐ | Approve / Suspend modal (zero PHI) |

---

## 6. Export & Submission Instructions

Once the Figma file is built:
1. Set share permissions to **Anyone with the link → Can view**.
2. Paste the real public URL into **Section 1** of this file and into **[README.md Section 20](../README.md#20-figma-design-link)**.
3. Export key overview frames (optional PNG backup) via Figma **Export → PNG (`2x`)** or **PDF** for presentation decks.
4. Keep **Mermaid diagram PNG exports** (`docs/architecture/er-diagram.png`, `docs/architecture/system-architecture.png`) separate from Figma exports.
5. Verify **zero real patient PII** appears anywhere in mockups (use fictional names like *Aarav Mehta*, *Dr. Priya Nair*, *Dr. Vikram Rao*).
