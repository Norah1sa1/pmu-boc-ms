---
name: "PMU BoC-MS Design System"
description: "Clean, dignified university service portal design system for the PMU Bank of Clothes Management System with navy blue, soft teal, and light gray accents."
---

## Overview

The PMU Bank of Clothes Management System (BoC-MS) embodies a **Corporate / Modern** university service aesthetic: calm, trustworthy, private, and welcoming. Designed for PMU students, eligible visitors, donors, and staff, the interface prioritizes dignity and clarity through generous white space, crisp typographic hierarchy, and restrained color accents.

Every surface feels organized and approachable—never clinical or charity-stereotyped. Cards use soft rounded corners and subtle elevation, while interactive controls use clear, verb-driven labels. The system supports English (LTR) by default and full Arabic (RTL) layout mirroring via `dir="rtl"`.

## Colors

The palette pairs a deep university **Navy Blue** primary for authority and focus with a **Soft Teal** secondary for welcoming, supportive actions, set against a crisp **White** and **Light Gray** neutral canvas.

- **Primary (Navy Blue):** Anchors primary actions, active navigation states, and institutional trust.
- **Secondary (Soft Teal):** Highlights availability, supportive actions, and positive progress without visual noise.
- **Neutrals & Surfaces:** Pure white (`surface-container-lowest`) cards sit on a whisper-soft cool-white canvas (`surface`) with light gray (`surface-variant`, `outline-variant`) dividers and subtle containers.
- **Semantic Status:** Success, warning, and error tokens are reserved strictly for status badges, request states, and form feedback.

```yaml
colors:
  brand-navy: "#1B365D"
  brand-teal: "#2A9D8F"
  primary: "#002046"
  on-primary: "#FFFFFF"
  primary-container: "#1B365D"
  on-primary-container: "#D6E3FF"
  secondary: "#006A60"
  on-secondary: "#FFFFFF"
  secondary-container: "#B4FFF2"
  on-secondary-container: "#003731"
  tertiary: "#321C00"
  on-tertiary: "#FFFFFF"
  tertiary-container: "#FFEEDE"
  on-tertiary-container: "#472A00"
  error: "#BA1A1A"
  on-error: "#FFFFFF"
  error-container: "#FFDAD5"
  on-error-container: "#930009"
  success: "#006C4A"
  on-success: "#FFFFFF"
  success-container: "#BEFFDC"
  on-success-container: "#002114"
  warning: "#9B4500"
  on-warning: "#FFFFFF"
  warning-container: "#FFDBCA"
  on-warning-container: "#331200"
  background: "#FFFFFF"
  on-background: "#0B1C30"
  surface: "#F8FAFC"
  surface-dim: "#E2E8F0"
  surface-bright: "#FFFFFF"
  surface-container-lowest: "#FFFFFF"
  surface-container-low: "#F1F5F9"
  surface-container: "#E8EEF5"
  surface-container-high: "#DCE4EF"
  surface-container-highest: "#D3DCE8"
  on-surface: "#0B1C30"
  surface-variant: "#E0E2EC"
  on-surface-variant: "#44474E"
  outline: "#74777F"
  outline-variant: "#CBD5E1"
  inverse-surface: "#213145"
  inverse-on-surface: "#EAF1FF"
  inverse-primary: "#AEC7F7"
  shadow: "#0B1C30"
  scrim: "#000000"
```

## Typography

The system pairs **Mulish** for clear, approachable headlines with **Instrument Sans** for crisp, legible UI and body copy, and **Spline Sans Mono** for item codes, request IDs, and tabular inventory counts. When switched to Arabic (`dir="rtl"`), screens load **IBM Plex Sans Arabic** alongside these families so Arabic glyphs render with matching weight and clarity.

```yaml
typography:
  display-lg:
    fontFamily: "Mulish"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 48px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Mulish"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Mulish"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Mulish"
    fontSize: 22px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: 0px
  headline-sm:
    fontFamily: "Mulish"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  title-md:
    fontFamily: "Instrument Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Instrument Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0.1px
  label-lg:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "Instrument Sans"
    fontSize: 11px
    fontWeight: 600
    lineHeight: 14px
    letterSpacing: 0.3px
  mono-md:
    fontFamily: "Spline Sans Mono"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
```

## Layout & Spacing

The desktop portal uses a persistent **256px left sidebar** paired with a **64px top navigation bar** and a fluid 12-column main content grid (`max-w-7xl`). On tablet and mobile viewports, the sidebar collapses into a slide-over drawer triggered from the top bar, and multi-column card grids collapse cleanly to 2 columns (`md`) and 1 column (`sm`). All spacing follows a strict 4px/8px grid.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 40px
  page-margin: 24px
```

## Elevation & Depth

Hierarchy relies primarily on **tonal surface contrast** (pure white `surface-container-lowest` cards resting on a `surface` `#F8FAFC` canvas) combined with **hairline `outline-variant` borders** and **subtle ambient shadows** (`0 1px 3px rgba(11, 28, 48, 0.06)`). Avoid heavy drop shadows, glassmorphism blurs, or decorative accent borders.

## Shapes

Cards, drawers, and form controls use friendly, modern rounded corners: `12px` (`md`) for standard cards and panels, `8px` (`DEFAULT`) for buttons and inputs, and `9999px` (`full`) for status pills, category chips, and avatars.

```yaml
rounded:
  sm: 4px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Interactions are crisp, calm, and understated. Hover and focus transitions complete within `120ms`, while drawers and modals decelerate smoothly over `220ms`. Only `transform`, `opacity`, and color properties animate, honoring `prefers-reduced-motion`.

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

- **Tone of voice:** Respectful, clear, and welcoming. Emphasize privacy, fairness, and ease of access without patronizing language.
- **Capitalisation:** Sentence case for headings, buttons, and form labels; Title Case only for proper nouns (e.g., "PMU Bank of Clothes").
- **Terminology:** Use "Beneficiary" (or "Student / Visitor"), "Donor", "Pickup Appointment", and "Request Item" consistently.
- **Button labels:** Always use specific verb phrases ("Request Item", "Schedule Pickup", "Submit Donation") rather than generic labels ("OK", "Submit").
- **Numbers & dates:** Use `tabular-nums` for all item counts, sizes, and request IDs (`BOC-2048`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
