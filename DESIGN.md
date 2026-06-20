---
name: Renew Construction System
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
  on-surface-variant: '#564334'
  inverse-surface: '#2f3131'
  inverse-on-surface: '#f1f1f1'
  outline: '#897362'
  outline-variant: '#ddc1ae'
  surface-tint: '#904d00'
  primary: '#904d00'
  on-primary: '#ffffff'
  primary-container: '#ff8c00'
  on-primary-container: '#623200'
  inverse-primary: '#ffb77d'
  secondary: '#5f5e5e'
  on-secondary: '#ffffff'
  secondary-container: '#e2dfde'
  on-secondary-container: '#636262'
  tertiary: '#5e5e5e'
  on-tertiary: '#ffffff'
  tertiary-container: '#aaaaaa'
  on-tertiary-container: '#3e3f3f'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdcc3'
  primary-fixed-dim: '#ffb77d'
  on-primary-fixed: '#2f1500'
  on-primary-fixed-variant: '#6e3900'
  secondary-fixed: '#e5e2e1'
  secondary-fixed-dim: '#c8c6c5'
  on-secondary-fixed: '#1c1b1b'
  on-secondary-fixed-variant: '#474746'
  tertiary-fixed: '#e3e2e2'
  tertiary-fixed-dim: '#c7c6c6'
  on-tertiary-fixed: '#1b1c1c'
  on-tertiary-fixed-variant: '#464747'
  background: '#f9f9f9'
  on-background: '#1a1c1c'
  surface-variant: '#e2e2e2'
typography:
  display-lg:
    fontFamily: Montserrat
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
  headline-md-mobile:
    fontFamily: Montserrat
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 32px
  headline-sm:
    fontFamily: Montserrat
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-bold:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.05em
  caption:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '400'
    lineHeight: 16px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 12px
  md: 24px
  lg: 48px
  xl: 80px
  container-max: 1280px
  gutter: 24px
  margin-mobile: 16px
---

## Brand & Style

The design system is engineered to project reliability, structural integrity, and modern professionalism. Targeted at commercial developers and high-end residential clients, the visual language balances the "raw" energy of construction with the "refined" execution of modern architecture.

The style is **Corporate / Modern** with a slight lean toward **Minimalism**. It utilizes expansive white space to denote precision and clarity. Elements are designed to feel "sturdy"—avoiding fragile or overly decorative flourishes—instead favoring solid blocks of color, intentional alignment, and a clear sense of order. The emotional response is one of safety, progress, and unwavering quality.

## Colors

The palette is rooted in a high-contrast industrial aesthetic. 

- **Primary (Safety Orange):** Reserved strictly for high-priority actions (CTAs), critical alerts, and brand highlights. It represents energy and visibility on the job site.
- **Secondary (Deep Charcoal/Black):** Used for primary typography, structural borders, and heavy-weight backgrounds to ground the design.
- **Tertiary (Architectural Gray):** Provides hierarchy in secondary text and UI decoration.
- **Neutral (Cloud White/Soft Gray):** The foundation of the UI, ensuring the interface feels airy and professional rather than cluttered.

Avoid using the primary orange for decorative elements that do not require user interaction to maintain the functional "safety" association of the color.

## Typography

This design system uses a dual-font strategy to balance character with utility. 

**Montserrat** is used for all headlines and display text. Its geometric construction mirrors architectural blueprints and provides a confident, bold presence. **Inter** is utilized for body copy and interface labels to ensure maximum legibility and a systematic, clean feel.

Headlines should utilize tight letter-spacing to appear more impactful. Labels and captions should use slightly increased tracking to maintain readability at smaller scales against dark backgrounds.

## Layout & Spacing

The layout follows a **Fixed Grid** philosophy for desktop to maintain structural rigidity, and a **Fluid Grid** for mobile devices. 

- **Desktop:** 12-column grid with a 1280px max-width, 24px gutters, and auto-margins. 
- **Tablet:** 8-column grid with 24px gutters and 32px side margins.
- **Mobile:** 4-column fluid grid with 16px gutters and 16px side margins.

The spacing rhythm is based on an 8px linear scale. Large vertical gaps (80px+) are encouraged between major sections to emphasize the "clean and solid" brand personality and prevent the content from feeling congested.

## Elevation & Depth

Hierarchy is established through **Tonal Layers** and **Low-contrast Outlines**. 

Surface depth is kept shallow to maintain a "solid" feel. Instead of floating shadows, we use 1px solid borders in a light gray (#E0E0E0) for containers. When depth is required (e.g., on a hovering card), use a "Hard Shadow" approach: a subtle, tight blur with 10-15% opacity, making the element feel like it is resting just above the surface rather than drifting.

Backgrounds should primarily be pure white, with section offsets using a very light neutral gray (#F5F5F5) to create distinct content zones without breaking the minimalist flow.

## Shapes

The shape language is **Soft (0.25rem)**. 

While the brand is modern, it avoids overly rounded or "bubbly" aesthetics. The slight radius (4px) on buttons, cards, and input fields serves to take the "edge" off the industrial look, making the digital experience feel engineered and approachable. Large components like service cards or hero containers may use the `rounded-lg` (8px) token for a slightly more sophisticated silhouette.

## Components

### Buttons
- **Primary:** Solid #FF8C00 with White text. Bold weight. No icons unless for directional navigation.
- **Secondary:** Solid #1A1A1A with White text. Used for secondary actions.
- **Outline:** 2px solid #1A1A1A with transparent background.

### Service Cards
Designed to showcase expertise. Use a 1px #E0E0E0 border, ample internal padding (32px), and a top-aligned icon or image. The title should be in Montserrat Semi-Bold.

### Timeline
The work process timeline uses a vertical 2px solid black line with "Safety Orange" nodes. Each step is numbered using the `label-bold` typography style to emphasize the methodical nature of the construction process.

### Forms
High-contrast inputs. Labels are placed above the field in `label-bold`. Inputs use a white background with a 1px gray border that transitions to a 2px Black border on focus. Error states are indicated by a 2px Safety Orange border.

### Chips/Badges
Small, rectangular tags with 2px radius. Used for "Project Status" or "Service Category". Use a light gray background with secondary charcoal text.