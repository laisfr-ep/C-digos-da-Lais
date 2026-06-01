---
name: Deep Data Logic
colors:
  surface: '#101415'
  surface-dim: '#101415'
  surface-bright: '#363a3b'
  surface-container-lowest: '#0b0f10'
  surface-container-low: '#191c1e'
  surface-container: '#1d2022'
  surface-container-high: '#272a2c'
  surface-container-highest: '#323537'
  on-surface: '#e0e3e5'
  on-surface-variant: '#c6c5d5'
  inverse-surface: '#e0e3e5'
  inverse-on-surface: '#2d3133'
  outline: '#908f9e'
  outline-variant: '#464653'
  surface-tint: '#bfc2ff'
  primary: '#bfc2ff'
  on-primary: '#181d8c'
  primary-container: '#000080'
  on-primary-container: '#777eea'
  inverse-primary: '#4b53bc'
  secondary: '#ddb7ff'
  on-secondary: '#490080'
  secondary-container: '#6f00be'
  on-secondary-container: '#d6a9ff'
  tertiary: '#2fd9f4'
  on-tertiary: '#00363e'
  tertiary-container: '#00262c'
  on-tertiary-container: '#0097ab'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e0e0ff'
  primary-fixed-dim: '#bfc2ff'
  on-primary-fixed: '#00006e'
  on-primary-fixed-variant: '#3239a3'
  secondary-fixed: '#f0dbff'
  secondary-fixed-dim: '#ddb7ff'
  on-secondary-fixed: '#2c0051'
  on-secondary-fixed-variant: '#6900b3'
  tertiary-fixed: '#a2eeff'
  tertiary-fixed-dim: '#2fd9f4'
  on-tertiary-fixed: '#001f25'
  on-tertiary-fixed-variant: '#004e5a'
  background: '#101415'
  on-background: '#e0e3e5'
  surface-variant: '#323537'
typography:
  headline-xl:
    fontFamily: Geist
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Geist
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Geist
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Geist
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Geist
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Geist
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
  label-sm:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 4px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 64px
  max-width: 1440px
---

## Brand & Style

This design system is built for high-performance database technology. The personality is authoritative, precise, and sophisticated. It targets engineers, architects, and CTOs who value reliability and technical depth.

The aesthetic follows a **Modern Corporate** style with **Glassmorphism** accents. It utilizes deep layering and subtle luminescence to represent the flow of data. The visual language conveys stability through a structured grid, while vibrant accents suggest innovation and speed. High-quality whitespace and sharp typography ensure that complex data remains readable and focused.

## Colors

The palette is anchored by a deep navy primary, serving as the canvas for all interfaces. This creates a focused, "lights-out" environment characteristic of developer tools and data monitoring consoles.

- **Primary (Deep Navy):** Used for backgrounds, sidebars, and primary navigation containers.
- **Secondary (Vibrant Purple):** Used for primary actions, highlight states, and decorative gradients that represent computational power.
- **Tertiary (Aqua Green):** Used for "success" states, live data indicators, and connectivity status.
- **Neutral:** A range of cool grays and off-whites used for secondary text and borders to maintain high legibility against the dark background.

## Typography

The system uses **Geist** for all core interface elements, taking advantage of its technical precision and optimal legibility in dark environments. For data-dense displays, code snippets, and system status labels, **JetBrains Mono** is utilized to provide a monospaced rhythm that feels native to the engineering workflow.

Headlines should use tighter letter-spacing for a "locked-in" professional look. Body text remains generous in line-height to prevent eye strain during long documentation or data-analysis sessions.

## Layout & Spacing

This design system employs a **Fixed Grid** model for marketing and documentation pages to ensure a premium, editorial feel. For dashboard and console views, a **Fluid Grid** is used to maximize the available screen real estate for data visualization.

- **Grid:** A 12-column system with a 24px gutter.
- **Rhythm:** All spacing is based on a 4px base unit to maintain mathematical consistency.
- **Breakpoints:**
  - **Mobile:** < 768px (4 columns, 16px margins).
  - **Tablet:** 768px - 1024px (8 columns, 24px margins).
  - **Desktop:** > 1024px (12 columns, 64px margins, max-width 1440px).

## Elevation & Depth

Depth is achieved through **Tonal Layers** and **Glassmorphism**, rather than heavy shadows. Since the background is deep navy, we use lighter shades of navy (surface-tints) to indicate height.

1. **Level 0 (Floor):** Pure #000080.
2. **Level 1 (Card/Container):** #0A0A96 (a slightly lighter navy) with a 1px border of 10% white.
3. **Level 2 (Popovers/Modals):** Lighter navy with a 20px backdrop blur (Glassmorphism) to allow the underlying data colors to bleed through subtly.
4. **Interactive Highlights:** Use an inner "glow" (a thin 1px stroke of Purple or Aqua) to indicate focus or active state, creating a "lithographic" tech effect.

## Shapes

The shape language is **Soft (0.25rem)**. This provides a professional, geometric feel that avoids the playfulness of fully rounded corners while still feeling contemporary. 

- **Small Components (Buttons, Inputs):** 0.25rem (4px).
- **Medium Components (Cards, Modals):** 0.5rem (8px).
- **Large Sections:** 0.75rem (12px).

Data visualizations and code blocks should maintain sharp or 2px corners to emphasize technical accuracy.

## Components

- **Buttons:** Primary buttons use a solid Vibrant Purple fill with white text. Secondary buttons use a ghost style (Aqua border) with Aqua text. All buttons have a 4px corner radius.
- **Inputs:** Darker than the container background to create an "etched" look. Use a 1px border of #1E1EAB. On focus, the border transitions to Aqua with a subtle outer glow.
- **Chips/Badges:** Small, monospaced labels using JetBrains Mono. Success states use a 10% opacity Aqua background with a solid Aqua border.
- **Cards:** Defined by a 1px border (#ffffff15). No shadows; depth is strictly tonal.
- **Lists:** Data rows use subtle alternating zebra striping or a 1px bottom border to separate entries. Hover states on list items should use a 5% white overlay.
- **Code Blocks:** High-contrast dark background (#000040) with a 4px radius and syntax highlighting based on the Secondary (Purple) and Tertiary (Aqua) colors.