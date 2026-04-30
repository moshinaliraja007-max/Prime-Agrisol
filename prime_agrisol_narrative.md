---
name: Prime Agrisol Narrative
colors:
  surface: '#f3faff'
  surface-dim: '#c7dde9'
  surface-bright: '#f3faff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#e6f6ff'
  surface-container: '#dbf1fe'
  surface-container-high: '#d5ecf8'
  surface-container-highest: '#cfe6f2'
  on-surface: '#071e27'
  on-surface-variant: '#40493d'
  inverse-surface: '#1e333c'
  inverse-on-surface: '#dff4ff'
  outline: '#707a6c'
  outline-variant: '#bfcaba'
  surface-tint: '#1b6d24'
  primary: '#0d631b'
  on-primary: '#ffffff'
  primary-container: '#2e7d32'
  on-primary-container: '#cbffc2'
  inverse-primary: '#88d982'
  secondary: '#00629e'
  on-secondary: '#ffffff'
  secondary-container: '#62b4fe'
  on-secondary-container: '#004470'
  tertiary: '#923357'
  on-tertiary: '#ffffff'
  tertiary-container: '#b14b6f'
  on-tertiary-container: '#ffedf0'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#a3f69c'
  primary-fixed-dim: '#88d982'
  on-primary-fixed: '#002204'
  on-primary-fixed-variant: '#005312'
  secondary-fixed: '#cfe5ff'
  secondary-fixed-dim: '#99cbff'
  on-secondary-fixed: '#001d34'
  on-secondary-fixed-variant: '#004a78'
  tertiary-fixed: '#ffd9e2'
  tertiary-fixed-dim: '#ffb1c7'
  on-tertiary-fixed: '#3f001c'
  on-tertiary-fixed-variant: '#7f2448'
  background: '#f3faff'
  on-background: '#071e27'
  surface-variant: '#cfe6f2'
typography:
  h1:
    fontFamily: Work Sans
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  h2:
    fontFamily: Work Sans
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
    letterSpacing: -0.01em
  subheading:
    fontFamily: Work Sans
    fontSize: 18px
    fontWeight: '700'
    lineHeight: '1.4'
    letterSpacing: 0.05em
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-caps:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: 0.1em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1280px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 48px
  section-padding: 80px
---

## Brand & Style

This design system is built on the pillars of **Professionalism, Reliability, and Sustainability**. It targets large-scale agricultural enterprises, civil engineers, and governmental bodies who require precision in irrigation and resource management. 

The visual style is **Corporate Modern with a Tactile twist**. It utilizes high-fidelity photography—specifically aerial agricultural patterns and macro engineering details—to establish authority. The interface emphasizes clean lines, ample whitespace to signify "clean water," and a structured hierarchy that reflects the systematic nature of engineering. Emotional resonance is achieved through "Industrial-Naturalism," where the precision of high-tech irrigation meets the organic warmth of successful harvests. Subtle entrance animations (0.3s fade-ins) and soft hover transitions on interactive elements provide a sense of refined technological capability.

## Colors

The palette is derived directly from the agricultural lifecycle:
- **Growth Green (#2E7D32):** Used for primary actions, success states, and brand-heavy components. It represents healthy crops and sustainability.
- **Precision Blue (#0277BD):** Used for secondary interactions, data visualizations, and information regarding water management.
- **Alert Red (#C62828):** Reserved strictly for subheadings to provide a high-contrast architectural break in long-form content, and for critical system alerts.
- **Soil Neutral (#455A64 & #795548):** Used for text, iconography, and subtle background partitions to ground the design in an earthy, reliable reality.
- **Surface:** A "Cool Paper" background (#F9FBF9) prevents the eye fatigue associated with pure white while maintaining a professional, sterile engineering feel.

## Typography

This design system utilizes **Work Sans** for headlines to provide a grounded, structural feel reminiscent of technical blueprints. **Inter** is used for body copy and UI labels to ensure maximum legibility across data-heavy tables and technical specifications.

Subheadings (specifically those using the accent red) should be rendered in `label-caps` or `subheading` styles to act as clear navigational anchors within service pages. Body text should maintain a generous line height (1.6) to ensure technical manuals and service descriptions remain approachable and easy to scan.

## Layout & Spacing

The layout follows a **Structured Fluid Grid** model. 
- **Desktop:** 12-column grid with a 1280px max-width container. 
- **Tablet:** 8-column grid with 24px gutters.
- **Mobile:** 4-column grid with 16px margins.

A 3-line hamburger menu is mandatory for both tablet and mobile viewports, anchored to the top right to keep the brand logo (top left) as the primary focal point. Product and Service cards use a strict 4-column span on desktop, transitioning to 2-column on tablet and full-width on mobile. Rhythm is maintained using an 8px base unit, with vertical section spacing typically set to 10 units (80px) to give the agricultural imagery room to "breathe."

## Elevation & Depth

To reflect the "High-Fidelity" requirement, the design system utilizes **Ambient Shadows**. Surfaces do not use heavy black shadows; instead, they use a soft, diffused shadow tinted with the Primary Green or Soil Neutral tones (e.g., `rgba(46, 125, 50, 0.08)`). 

- **Level 0 (Base):** Flat background for the main canvas.
- **Level 1 (Cards):** Subtle 1px border (#ECEFF1) with a low-spread shadow.
- **Level 2 (Hover/Modals):** Increased shadow spread and a slight upward translation (-4px) to indicate interactivity.
- **Level 3 (Navigation):** A fixed top navigation bar with a very soft bottom blur and 95% opacity to allow background colors to bleed through slightly.

## Shapes

The shape language is **Soft (0.25rem)**. While a technical engineering brand often defaults to sharp corners, this design system uses slight rounding to echo the organic nature of agriculture and the flow of water. 

- **Buttons & Inputs:** 4px (0.25rem) corner radius.
- **Cards & Large Containers:** 8px (0.5rem) corner radius.
- **Images:** Should feature consistent 8px rounding or be contained within structured, sharp-edged frames if used in a gallery/portfolio context.

## Components

### Buttons
- **Primary:** Solid Primary Green (#2E7D32) with white text. High-contrast hover state using a slightly darker shade.
- **Secondary:** Outlined Precision Blue (#0277BD) with 2px border.
- **Tertiary:** Text-only with an arrow icon for "Read More" links.

### Cards
Service and Product cards feature a top-aligned image (16:9 ratio), a Subheading in Accent Red, followed by a H2 headline and short body text. On hover, cards should elevate slightly with a subtle scale effect (1.02x).

### Form Fields
Inputs use a "Flat-Bottom" or "Soft Box" style with a light gray fill (#F1F3F4) and a 2px bottom border that animates to Primary Green upon focus.

### Navigation (Mobile/Tablet)
The 3-line hamburger menu should trigger a full-screen overlay or a right-side drawer. Links within the menu should be large and easy to tap, separated by thin Soil Neutral dividers.

### Data Visualization
Charts and graphs should exclusively use the Primary Green, Precision Blue, and Soil Neutral palette to ensure technical data feels integrated with the brand aesthetic.