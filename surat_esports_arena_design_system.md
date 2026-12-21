---
name: "Surat Esports Arena Design System"
description: "High-precision dark esports platform design system with deep charcoal surfaces, neon purple, electric blue, and subtle orange accents for tournament operations and competitive gaming."
---

## Overview

Surat Esports Arena is a production-grade competitive gaming and tournament management platform built for players, squad captains, and tournament organizers in Surat, Gujarat, India. The visual language is engineered for clarity under pressure: deep obsidian and charcoal surfaces keep focus on match brackets, live leaderboards, and registration flows, while neon purple, electric blue, and subtle orange accents signal interactive hierarchy, live broadcast states, and podium placements.

The design style blends **Tonal Layering** with restrained **Glassmorphism** for floating navigation and broadcast overlays, avoiding heavy gradients, decorative clutter, or cheap gaming tropes. Desktop dashboards feel like broadcast-grade esports operations software; mobile views prioritize fast, thumb-friendly registration and schedule checks.

## Colors

The palette is dark-first, anchored on deep charcoal surfaces (`#111318` and `#0C0E13`) rather than pure black to prevent text halation. **Neon Purple** serves as the primary brand and action color, **Electric Blue** anchors secondary controls and live stream states, and **Subtle Orange** highlights podium ranks, alerts, and featured prize pools.

```yaml
colors:
  success: "#4ADE80"
  on-success: "#052E16"
  warning: "#FBBF24"
  on-warning: "#451A03"
  dark:
    primary: "#DDB7FF"
    on-primary: "#490080"
    primary-container: "#B76DFF"
    on-primary-container: "#260046"
    secondary: "#7BD0FF"
    on-secondary: "#00354A"
    secondary-container: "#00A6E0"
    on-secondary-container: "#00374D"
    tertiary: "#FFB783"
    on-tertiary: "#4F2500"
    tertiary-container: "#D97722"
    on-tertiary-container: "#291000"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#111318"
    on-background: "#E2E2E9"
    surface: "#111318"
    surface-dim: "#111318"
    surface-bright: "#37393F"
    surface-container-lowest: "#0C0E13"
    surface-container-low: "#1A1B21"
    surface-container: "#1E2025"
    surface-container-high: "#282A2F"
    surface-container-highest: "#33353A"
    on-surface: "#E2E2E9"
    surface-variant: "#4D4354"
    on-surface-variant: "#CFC2D6"
    outline: "#988D9F"
    outline-variant: "#4D4354"
    inverse-surface: "#E2E2E9"
    inverse-on-surface: "#2E3036"
    inverse-primary: "#842BD2"
    shadow: "#000000"
    scrim: "#000000"
```

## Typography

A three-font technical pairing provides sharp broadcast authority and crisp data legibility:
- **Titillium Web** for display and headline roles, delivering angular, competitive esports character.
- **PT Sans** for body copy, form labels, and tournament rules, ensuring high readability across mobile and desktop.
- **Red Hat Mono** for Free Fire UIDs, Registration IDs, Room IDs, match timestamps, and tabular leaderboard figures.

```yaml
typography:
  display-lg:
    fontFamily: "Titillium Web"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 54px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Titillium Web"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.25px
  display-md:
    fontFamily: "Titillium Web"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 42px
    letterSpacing: -0.25px
  display-md-mobile:
    fontFamily: "Titillium Web"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.2px
  headline-lg:
    fontFamily: "Titillium Web"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.15px
  headline-md:
    fontFamily: "Titillium Web"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  headline-sm:
    fontFamily: "Titillium Web"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "PT Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "PT Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "PT Sans"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0.1px
  label-lg:
    fontFamily: "Titillium Web"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.2px
  label-md:
    fontFamily: "Titillium Web"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.3px
  label-sm:
    fontFamily: "Titillium Web"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 14px
    letterSpacing: 0.4px
  mono-md:
    fontFamily: "Red Hat Mono"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0px
  mono-sm:
    fontFamily: "Red Hat Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

The public website uses a fluid 12-column grid capped at `1280px` on desktop with `24px` page margins and `16px`–`24px` gutters, collapsing to single-column or 2-column compact cards on mobile (`390px`) with a bottom navigation bar. The Admin Dashboard uses a persistent `260px` left sidebar on desktop (`>= 1024px`) and a slide-over drawer on mobile, paired with dense, scannable data tables and KPI grids.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 48px
  page-margin: 24px
```

## Elevation & Depth

Hierarchy is established primarily through **tonal surface stepping** (`surface-container-lowest` -> `surface-container-low` -> `surface-container` -> `surface-container-high`) and crisp `1px` `outline-variant` borders. Translucent glassmorphism (`backdrop-blur-md` over semi-opaque `surface-container`) is reserved strictly for sticky top navigation bars, modal overlays, and live broadcast HUDs. Never use heavy drop shadows or glowing neon blobs.

## Shapes

Angular precision with controlled softening: buttons and inputs use `8px` (`DEFAULT`), cards and panels use `12px` (`md`), modals and featured hero containers use `16px` (`lg`), and status pills/avatars use `full`.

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

Interactions are crisp and immediate. Button states, tab switches, and table row hovers settle within `120ms`. Modals, drawers, and step transitions decelerate over `220ms`. All animations respect `prefers-reduced-motion` and animate only `transform`, `opacity`, and color.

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

- **Tone of voice:** Direct, competitive, operational, and welcoming to regional players in Surat. Avoid hype clichés ("Elevate", "Unleash", "Revolutionary").
- **Capitalisation:** Title Case for navigation items, tournament titles, and primary CTAs; Sentence case for rules, descriptions, and form helper text.
- **Terminology:** Always use *Tournament*, *Squad / Duo / Solo*, *IGN (In-Game Name)*, *UID*, *Room ID & Password*, *Prize Pool*, and *IST (Asia/Kolkata)*.
- **Button labels:** Action-oriented verb phrases (`Register Squad`, `Create Tournament`, `Approve Team`, `Export CSV Report`).
- **Numbers & Dates:** Currency in `₹` (INR) with comma grouping (`₹25,000`), timestamps in `IST` (`8:00 PM – 9:00 PM IST`), and `tabular-nums` on all scores, ranks, and slot counts.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Table** → `@components/table.html` — `table-standard`, `table-interactive`, `table-selectable`
