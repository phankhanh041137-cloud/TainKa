---
name: Tain Ka Design System
colors:
  surface: '#f9f9f9'
  surface-dim: '#dadada'
  surface-bright: '#f9f9f9'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f3f3'
  surface-container: '#eeeeee'
  surface-container-high: '#e8e8e8'
  surface-container-highest: '#e2e2e2'
  on-surface: '#1a1c1c'
  on-surface-variant: '#554240'
  inverse-surface: '#2f3131'
  inverse-on-surface: '#f1f1f1'
  outline: '#887270'
  outline-variant: '#dbc1be'
  surface-tint: '#98443e'
  primary: '#98443e'
  on-primary: '#ffffff'
  primary-container: '#f28b82'
  on-primary-container: '#6d2420'
  inverse-primary: '#ffb3ac'
  secondary: '#5d5f5f'
  on-secondary: '#ffffff'
  secondary-container: '#dfe0e0'
  on-secondary-container: '#616363'
  tertiary: '#5e5e5e'
  on-tertiary: '#ffffff'
  tertiary-container: '#a8a7a7'
  on-tertiary-container: '#3d3d3d'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdad6'
  primary-fixed-dim: '#ffb3ac'
  on-primary-fixed: '#3f0204'
  on-primary-fixed-variant: '#7a2e29'
  secondary-fixed: '#e2e2e2'
  secondary-fixed-dim: '#c6c6c7'
  on-secondary-fixed: '#1a1c1c'
  on-secondary-fixed-variant: '#454747'
  tertiary-fixed: '#e4e2e2'
  tertiary-fixed-dim: '#c8c6c6'
  on-tertiary-fixed: '#1b1c1c'
  on-tertiary-fixed-variant: '#474747'
  background: '#f9f9f9'
  on-background: '#1a1c1c'
  surface-variant: '#e2e2e2'
typography:
  display:
    fontFamily: Plus Jakarta Sans
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
    letterSpacing: 0.01em
  label-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.02em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1280px
  gutter: 24px
  margin-desktop: 64px
  margin-tablet: 32px
  margin-mobile: 20px
---

## Brand & Style

The design system is built on the philosophy of "Warm Professionalism." It bridges the gap between high-end service quality and approachable human connection. Designed for the 2026 landscape, it moves away from sterile corporate aesthetics toward a "Soft Minimalist" aesthetic—one that prioritizes emotional well-being and clarity.

The target audience consists of creators and businesses seeking streamlined quality management. The UI should evoke a sense of relief and organized calm. By utilizing generous whitespace and a "Natural-Tech" vibe, the design system ensures that complex service setup tasks feel effortless and pleasant rather than clinical.

## Colors

The palette is anchored by **Pastel Red**, a soft, warm hue that signals energy and passion without the aggression of traditional reds. This is balanced by a dominant use of **Secondary White** and **Neutral Gray** to maintain a fresh, airy atmosphere.

- **Primary (Pastel Red):** Used for primary actions, progress indicators, and key brand moments.
- **Secondary (White):** The foundation of the UI, used for surfaces and containers to maximize light.
- **Soft Charcoal (Light Black):** Used for typography and iconography to ensure high legibility while appearing softer and more organic than pure black.
- **Background Neutral:** A very faint off-white used to distinguish background layers from elevated white cards.

## Typography

The design system utilizes **Plus Jakarta Sans** across all levels. This typeface was chosen for its modern, geometric structure tempered by soft, rounded terminals that mirror the brand's friendly personality.

For headlines, use tighter letter spacing to create a compact, confident look. Body text should maintain generous line heights to promote readability and "breathing room," consistent with the minimalist philosophy. Mobile adjustments focus on reducing scale for smaller viewports while maintaining touch-friendly line heights.

## Layout & Spacing

This design system employs a **Fluid Grid** with fixed outer margins. The layout is governed by an 8px base unit to ensure mathematical harmony across all components.

- **Desktop:** 12-column grid with 64px side margins. Elements are encouraged to float within large whitespace containers.
- **Tablet:** 8-column grid with 32px side margins. 
- **Mobile:** 4-column grid with 20px side margins.

Spacing should be "extravagant." Use larger gaps between sections (80px-120px) to prevent the user from feeling overwhelmed by information. Content should reflow vertically on mobile, with horizontal padding increasing slightly to maintain the "relaxed" feel.

## Elevation & Depth

To maintain a "Fresh and Natural" atmosphere, this design system avoids heavy shadows. Instead, it uses **Tonal Layering** and **Soft Ambient Occlusion**.

- **Level 0 (Background):** Neutral light gray (#F9F9F9).
- **Level 1 (Cards/Containers):** Pure white surfaces with a subtle, ultra-diffused shadow (0px 4px 20px rgba(0,0,0,0.04)).
- **Level 2 (Interactive/Floating):** Used for menus and active states, utilizing a slightly deeper but still soft shadow (0px 10px 30px rgba(0,0,0,0.06)).

The "Glassmorphism" effect may be used sparingly for navigation bars, utilizing a heavy backdrop blur (20px) and 80% opacity white to keep the background colors visible as the user scrolls.

## Shapes

Shapes in this design system are intentionally soft and approachable. The "Rounded" setting (0.5rem base) is the minimum, but for larger cards and main containers, `rounded-xl` (1.5rem) should be the standard to evoke a "friendly and safe" emotional response. 

Interactive elements like buttons should feel "squishy" and organic—avoid sharp 90-degree angles entirely.

## Components

### Buttons
Primary buttons use the Pastel Red background with White text. They feature a generous internal padding (16px 32px) and use the `rounded-xl` radius. Hover states should involve a subtle scale-up (1.02x) rather than a color darken, maintaining the "soft" feel.

### Input Fields
Inputs should be borderless or use a very light charcoal stroke (10% opacity). The background should be a soft gray to contrast against white cards. Focus states should use a 2px Pastel Red ring with an outer glow.

### Cards
Cards are the primary content vehicle. They must have a minimum of 32px internal padding. They should never have heavy borders; instead, use the Level 1 elevation shadow to define their boundaries against the neutral background.

### Chips & Tags
Used for quality management status. These should use "Low-Chroma" versions of the primary color (pale pinks) with Charcoal text to keep them informative but unobtrusive.

### Icons
Simple, thin-stroke (2px) icons with rounded caps and joins. Avoid filled icons unless used for an "active" navigation state. Icons should be scaled to 24px within a 48px touch target.