---
name: Lumen Digital
colors:
  surface: '#f7f9fb'
  surface-dim: '#d8dadc'
  surface-bright: '#f7f9fb'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f2f4f6'
  surface-container: '#eceef0'
  surface-container-high: '#e6e8ea'
  surface-container-highest: '#e0e3e5'
  on-surface: '#191c1e'
  on-surface-variant: '#434655'
  inverse-surface: '#2d3133'
  inverse-on-surface: '#eff1f3'
  outline: '#737686'
  outline-variant: '#c3c6d7'
  surface-tint: '#0053db'
  primary: '#004ac6'
  on-primary: '#ffffff'
  primary-container: '#2563eb'
  on-primary-container: '#eeefff'
  inverse-primary: '#b4c5ff'
  secondary: '#565e74'
  on-secondary: '#ffffff'
  secondary-container: '#dae2fd'
  on-secondary-container: '#5c647a'
  tertiary: '#943700'
  on-tertiary: '#ffffff'
  tertiary-container: '#bc4800'
  on-tertiary-container: '#ffede6'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dbe1ff'
  primary-fixed-dim: '#b4c5ff'
  on-primary-fixed: '#00174b'
  on-primary-fixed-variant: '#003ea8'
  secondary-fixed: '#dae2fd'
  secondary-fixed-dim: '#bec6e0'
  on-secondary-fixed: '#131b2e'
  on-secondary-fixed-variant: '#3f465c'
  tertiary-fixed: '#ffdbcd'
  tertiary-fixed-dim: '#ffb596'
  on-tertiary-fixed: '#360f00'
  on-tertiary-fixed-variant: '#7d2d00'
  background: '#f7f9fb'
  on-background: '#191c1e'
  surface-variant: '#e0e3e5'
typography:
  headline-xl:
    fontFamily: Inter
    fontSize: 60px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Inter
    fontSize: 30px
    fontWeight: '600'
    lineHeight: '1.3'
    letterSpacing: -0.01em
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
    letterSpacing: '0'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
    letterSpacing: '0'
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
    letterSpacing: 0.01em
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 4px
  container-max: 1280px
  gutter: 24px
  margin-mobile: 20px
  margin-desktop: 40px
---

## Brand & Style
The design system is engineered to evoke surgical precision and high-end engineering. It targets a sophisticated audience of decision-makers and founders who value technical excellence and understated luxury. The aesthetic is **Clean Minimalist**, borrowing from the functional clarity of aerospace interfaces and the premium tactility of high-end hardware.

The emotional response should be one of immediate trust and clarity. By utilizing vast white space, rigorous alignment, and a strict color hierarchy, the interface feels intentional and lightweight. It avoids decorative flourishes in favor of "utility-as-beauty," where the quality of the typography and the subtle interplay of light and shadow define the premium experience.

## Colors
The palette is rooted in a "Pure Light" philosophy. The primary background uses a subtle off-white to reduce eye strain while maintaining a sterile, high-end feel.

- **Primary (Cobalt Blue):** Used sparingly for high-intent actions, progress indicators, and focal points. It represents intelligence and digital proficiency.
- **Secondary (Dark Slate):** Reserved for primary headings and core body text to ensure maximum legibility and a grounded, authoritative presence.
- **Neutral (Slate Tints):** A range of cool grays are used for secondary text, icons, and subtle surface divisions.
- **Borders:** A consistent, ultra-fine 1px slate tint is used for structural definition without adding visual weight.

## Typography
The typography system relies exclusively on **Inter** for its neutral, systematic, and highly legible qualities. It scales from massive, impactful headlines for brand storytelling to micro-labels for technical data.

Large headlines utilize tight letter-spacing and heavy weights to create a sense of "gravity" and importance. Body text is optimized for long-form reading with generous line-heights. Small labels often use increased tracking and uppercase styling to denote metadata or secondary status cues, maintaining a highly structured and organized information hierarchy.

## Layout & Spacing
The design system utilizes a **12-column fluid grid** for desktop, transitioning to 8 columns for tablet and 4 columns for mobile. The spacing rhythm is strictly based on a 4px baseline, ensuring all components and containers align to a mathematical grid.

Layouts should prioritize "intentional emptiness." Content blocks should be grouped logically with generous outer margins to allow the interface to breathe. 

- **Desktop:** 1280px max-width, 24px gutters, 40px side margins.
- **Tablet:** Fluid width, 20px gutters, 32px side margins.
- **Mobile:** Fluid width, 16px gutters, 20px side margins.

## Elevation & Depth
Depth in this design system is achieved through **low-contrast outlines** and **ambient shadows**. We avoid heavy dropshadows in favor of "floating" layers that feel light and ethereal.

- **Level 0 (Base):** Primary background (#f8fafc).
- **Level 1 (Cards/Containers):** Pure white surface (#ffffff) with a 1px border (#e2e8f0). No shadow.
- **Level 2 (Hover/Active):** Pure white surface with an ultra-diffused 8% opacity shadow (0px 4px 20px).
- **Level 3 (Modals/Overlays):** Pure white surface with a multi-layered shadow (0px 10px 40px 0px rgba(15, 23, 42, 0.05)).

Interactive elements use subtle Y-axis shifts on hover to indicate tactility without breaking the minimalist aesthetic.

## Shapes
The shape language is defined by a consistent **12px (0.75rem)** radius for standard components like buttons, inputs, and cards. This radius strikes a balance between the organic softness of consumer tech and the rigid precision of enterprise software.

- **Standard Elements:** 12px corner radius.
- **Large Sections:** 24px corner radius.
- **Small Utilities (Checkboxes/Chips):** 6px corner radius.
- **Icon Enclosures:** 8px corner radius for a "squircle" feel.

## Components

### Buttons
- **Primary:** Cobalt blue background, white text. No border. High-contrast and clear.
- **Secondary:** Pure white background, 1px slate border, slate text. 
- **Tertiary:** Ghost style, no background/border, cobalt or slate text.

### Inputs
- **Text Fields:** White background, 1px #e2e8f0 border, 12px radius. Focused state shifts border to Cobalt Blue with a 2px soft glow (shadow).
- **Labels:** Positioned strictly above the field using `label-md` typography.

### Cards
- Always use a white background.
- 1px border (#e2e8f0) is the primary separator.
- Use internal padding of 24px or 32px for content-heavy sections.

### Navigation
- Top navigation bar is persistent, with a backdrop-blur effect (Glassmorphism) when scrolling over content.
- 1px bottom border provides subtle separation from the page body.

### Chips & Badges
- Used for status and filtering.
- Subtle background tints (e.g., 10% opacity of the status color) with 6px radius.
- Text is always `label-sm` for crispness.