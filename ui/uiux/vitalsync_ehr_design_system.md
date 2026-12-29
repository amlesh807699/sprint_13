---
name: "VitalSync EHR Design System"
description: "Clean, trustworthy enterprise healthcare SaaS design system for VitalSync EHR connecting Patients, Doctors, and Administrators."
---

## Overview

VitalSync EHR is an enterprise healthcare management platform designed to feel clinical, calm, and immediately trustworthy. Its visual language balances high-density clinical precision with generous breathing room so patients, physicians, and administrators can complete critical workflows—scheduling, reviewing records, issuing prescriptions, and managing provider credentials—without cognitive overload.

The design follows a **Corporate / Modern** enterprise SaaS style: crisp `#FFFFFF` surface cards over a cool `#F8FAFC` canvas, clear typographic hierarchy in **Inter**, restrained use of **Primary Navy** (`#0F2942`) for primary navigation and authority, and **Primary Teal** (`#0D9488`) for active clinical accents and interactive focus. Unnecessary gradients, decorative flourishes, and glassmorphism are strictly avoided.

## Colors

The palette preserves VitalSync's exact brand and semantic colors while ensuring WCAG 2.1 AA contrast across all interactive and clinical states.

- **Primary Navy (`#0F2942`):** Core brand authority, primary action buttons, active sidebar navigation, and key headings.
- **Primary Teal (`#0D9488`):** Healthcare accent for active indicators, links, focus rings, and secondary clinical highlights.
- **Background (`#F8FAFC`) & Surface (`#FFFFFF`):** Cool slate canvas with pure white elevated cards for effortless scanning.
- **Text Hierarchy (`#172B3A` & `#64748B`):** Deep slate ink for primary copy and muted slate for metadata, timestamps, and secondary labels.
- **Semantic Statuses:** Strict state-only usage for Success (`#16A34A`), Warning (`#D97706`), and Error (`#DC2626`), paired with accessible container tints.

```yaml
colors:
  primary: "#0F2942"
  on-primary: "#FFFFFF"
  primary-container: "#E9F1FF"
  on-primary-container: "#011D35"
  secondary: "#0D9488"
  on-secondary: "#00201D"
  secondary-dark: "#006A61"
  on-secondary-dark: "#FFFFFF"
  secondary-container: "#CCFBF1"
  on-secondary-container: "#003732"
  background: "#F8FAFC"
  on-background: "#172B3A"
  surface: "#FFFFFF"
  on-surface: "#172B3A"
  surface-low: "#F1F5F9"
  on-surface-low: "#172B3A"
  surface-variant: "#EFF1F3"
  on-surface-variant: "#43474D"
  secondary-text: "#64748B"
  outline: "#CBD5E1"
  outline-variant: "#E2E8F0"
  success: "#16A34A"
  on-success: "#272727"
  success-container: "#DCFCE7"
  on-success-container: "#14532D"
  warning: "#D97706"
  on-warning: "#2A2A2A"
  warning-container: "#FEF3C7"
  on-warning-container: "#78350F"
  error: "#DC2626"
  on-error: "#FFFFFF"
  error-container: "#FEE2E2"
  on-error-container: "#7F1D1D"
```

## Typography

VitalSync uses **Inter** across all interface roles for its exceptional legibility in clinical tables, forms, and dashboards, paired with **JetBrains Mono** for medical record numbers (MRNs), prescription IDs, and tabular timestamps.

```yaml
typography:
  display-lg:
    fontFamily: "Inter"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 44px
    letterSpacing: -0.75px
  display-lg-mobile:
    fontFamily: "Inter"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Inter"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.5px
  headline-md:
    fontFamily: "Inter"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: -0.25px
  title-lg:
    fontFamily: "Inter"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: -0.15px
  title-md:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Inter"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  label-md:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.25px
  label-sm:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.4px
  mono-sm:
    fontFamily: "JetBrains Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

The layout uses a responsive **12-column fluid grid** on desktop (`1440px`), collapsing to an **8-column grid** on tablet (`768px`) and a **single-column stack** on mobile (`390px`). All spacing adheres strictly to a **4px / 8px** base scale, with a minimum **44px × 44px** interactive touch target on mobile and tablet controls.

- **Desktop (`lg` / `1440px`):** Fixed `256px` left sidebar navigation + fluid main content area with `24px`–`32px` page padding.
- **Tablet (`md` / `768px`):** Collapsible navigation drawer triggered from the top bar, 2-column card grids, and `24px` page padding.
- **Mobile (`390px`):** Top compact header with drawer trigger, bottom navigation bar for primary destinations, `16px` page padding, and data tables transformed into scannable stacked cards.

```yaml
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  2xl: 48px
  touch: 44px
```

## Elevation & Depth

Hierarchy relies on tonal contrast (`#FFFFFF` cards on `#F8FAFC` background), crisp `1px` `outline-variant` (`#E2E8F0`) borders, and subtle ambient shadows (`0 1px 3px rgba(15, 41, 66, 0.06)`). Modals and confirmation dialogs use a higher shadow tier (`0 12px 32px rgba(15, 41, 66, 0.14)`) with a clean semi-opaque navy scrim (`rgba(15, 41, 66, 0.45)`). Avoid heavy drop shadows, neon glows, or backdrop blurs.

## Shapes

Cards, modals, and form containers use **8px–12px** rounded corners to feel approachable yet structured.

```yaml
rounded:
  sm: 4px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  full: 9999px
```

## Motion & Micro-interaction

Transitions are crisp, understated, and strictly functional. Interactive controls respond immediately to hover and focus, while drawers and modals enter with a smooth deceleration curve.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone:** Calm, clear, reassuring, and clinically precise. Avoid marketing buzzwords or casual slang.
- **Capitalisation:** Sentence case for headings, labels, buttons, and table headers (`Book appointment`, `Pending approval`).
- **Action Labels:** Use clear verb phrases (`Confirm appointment`, `Approve doctor`, `Print prescription`, `Create medical record`).
- **Privacy & Role Boundaries:** Never expose clinical diagnoses, allergies, or prescription details in Administrator views. Clearly indicate role context and authorization status.
- **Dates & Numbers:** Use consistent `MMM D, YYYY` dates (e.g., `Dec 29, 2026`), `12-hour` times (`10:30 AM`), and `tabular-nums` for all metrics, fees, and timestamps.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Table** → `@components/table.html` — `table-standard`, `table-interactive`, `table-selectable`

## Do's and Don'ts

- **Do** pair every status badge with text, semantic color, and an icon for WCAG 2.1 AA accessibility.
- **Do** enforce minimum `44px × 44px` touch targets on all buttons, inputs, and mobile nav items.
- **Don't** use unnecessary gradients, decorative blobs, or `backdrop-blur`.
- **Don't** display sensitive medical records, diagnoses, allergies, or prescriptions to Administrators.
