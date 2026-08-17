---
name: Lumière Reserve
colors:
  surface: '#faf9f6'
  surface-dim: '#dbdad7'
  surface-bright: '#faf9f6'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f4f3f1'
  surface-container: '#efeeeb'
  surface-container-high: '#e9e8e5'
  surface-container-highest: '#e3e2e0'
  on-surface: '#1a1c1a'
  on-surface-variant: '#3f4945'
  inverse-surface: '#2f312f'
  inverse-on-surface: '#f2f1ee'
  outline: '#6f7975'
  outline-variant: '#bfc9c4'
  surface-tint: '#22695a'
  primary: '#004337'
  on-primary: '#ffffff'
  primary-container: '#0f5c4d'
  on-primary-container: '#8ed2bf'
  inverse-primary: '#8fd4c1'
  secondary: '#805600'
  on-secondary: '#ffffff'
  secondary-container: '#ffc56a'
  on-secondary-container: '#775000'
  tertiary: '#602b1f'
  on-tertiary: '#ffffff'
  tertiary-container: '#7c4134'
  on-tertiary-container: '#ffb2a1'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#abf0dc'
  primary-fixed-dim: '#8fd4c1'
  on-primary-fixed: '#002019'
  on-primary-fixed-variant: '#005143'
  secondary-fixed: '#ffddaf'
  secondary-fixed-dim: '#f6bd62'
  on-secondary-fixed: '#281800'
  on-secondary-fixed-variant: '#614000'
  tertiary-fixed: '#ffdad3'
  tertiary-fixed-dim: '#ffb4a4'
  on-tertiary-fixed: '#380d05'
  on-tertiary-fixed-variant: '#6f372a'
  background: '#faf9f6'
  on-background: '#1a1c1a'
  surface-variant: '#e3e2e0'
  surface-card: '#FFFFFF'
  gold-light: '#FBF3E3'
  success-deep: '#2E9B5B'
  success-soft: '#EAF6EF'
  alert-deep: '#E85C5C'
  alert-soft: '#FFF0EE'
typography:
  display:
    fontFamily: IBM Plex Sans Arabic
    fontSize: 40px
    fontWeight: '600'
    lineHeight: 52px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: IBM Plex Sans Arabic
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-lg-mobile:
    fontFamily: IBM Plex Sans Arabic
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  headline-md:
    fontFamily: IBM Plex Sans Arabic
    fontSize: 24px
    fontWeight: '500'
    lineHeight: 32px
  body-lg:
    fontFamily: IBM Plex Sans Arabic
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: IBM Plex Sans Arabic
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: IBM Plex Sans Arabic
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
    letterSpacing: 0.01em
  label-sm:
    fontFamily: IBM Plex Sans Arabic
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
  base: 8px
  container-padding: 32px
  gutter: 24px
  card-gap: 24px
  section-margin: 48px
---

## Brand & Style

The design system is engineered for a premium restaurant management SaaS, prioritizing high-end hospitality and effortless operational control. The aesthetic is **Modern Minimalist with a Tactile Luxury edge**, evoking the feeling of a crisp white tablecloth and a meticulously curated menu.

The target audience consists of restaurateurs and front-of-house managers who require a calm, sophisticated interface that reduces cognitive load during high-pressure service hours. The UI avoids the typical "utilitarian dashboard" look in favor of a bright, airy, and expansive environment. Key visual characteristics include:
- **Expansive Whitespace:** Strategic padding to allow data to breathe.
- **Organic Sophistication:** A blend of deep forest greens and champagne golds to signify exclusivity.
- **RTL-First Excellence:** A layout architecture specifically optimized for modern Arabic typography, ensuring balance and legibility.

## Colors

The palette is anchored in **#FAF9F6 (Off-White)**, providing a softer, more luxurious foundation than pure white. The **Primary Green (#0F5C4D)** serves as the "Signature" color, used for high-importance actions and navigation states.

**Champagne Gold (#C8943E)** is utilized sparingly as a secondary accent to denote "VIP" status, premium reservations, or special events. Functional colors (Success and Alert) are implemented with a dual-tone approach: a deep, high-contrast ink for text and a soft, desaturated wash for backgrounds to maintain the "Bright and Airy" requirement without sacrificing accessibility.

## Typography

The design system utilizes **IBM Plex Sans Arabic** (represented by the `ibmPlexSans` token) to achieve a modern, clean, and highly legible RTL experience. The font choice balances technical precision with a friendly, contemporary character.

- **Headlines:** Use Semi-Bold weights with slightly tighter letter-spacing to create a strong visual anchor for page titles.
- **Body Text:** Standardized at 16px for optimal readability on tablet and desktop management screens.
- **Labels:** Uppercase styles are avoided to maintain an elegant, understated tone; instead, medium and semi-bold weights are used to differentiate metadata from body text.

## Layout & Spacing

The layout follows a **Fixed-Fluid hybrid grid**. The main navigation is docked to the right (RTL), while the content area uses a 12-column grid that scales to a maximum width of 1600px, after which it centers with generous side margins.

- **Margins:** Large 32px or 48px margins are used to enforce the "uncluttered" feel.
- **Rhythm:** An 8px linear scale governs all spacing.
- **Mobile Adaptation:** On mobile devices, the 12-column grid collapses to a single column with 16px gutters, and primary actions are moved to a floating bottom bar for ease of use in a busy kitchen or dining room environment.

## Elevation & Depth

To maintain the "luxurious and clean" aesthetic, this design system rejects heavy shadows in favor of **Tonal Layers and Soft Ambient Occlusion**.

- **Level 0 (Background):** #FAF9F6 — The foundation.
- **Level 1 (Cards/Containers):** #FFFFFF — Elevated slightly with a very soft, diffused shadow (15% opacity Primary Green tint, 20px blur, 4px offset).
- **Level 2 (Dropdowns/Modals):** #FFFFFF — Higher elevation with a more pronounced shadow and a 1px border using #EAF6EF to define edges without harshness.
- **Interactive States:** Hovering over a card should not increase shadow depth significantly; instead, a subtle 1px Primary Green border-inset or a slight Champagne Gold tint shift is preferred.

## Shapes

The shape language is defined by **Large Rounded Corners**, contributing to a soft, modern, and welcoming interface.

- **Small Components (Buttons, Inputs):** 8px (0.5rem) radius.
- **Medium Components (Cards, Modals):** 16px (1rem) radius.
- **Large Components (Main Content Areas):** 24px (1.5rem) radius.
- **Interactive Elements:** Buttons utilize the standard 8px radius; "Pill" shapes are reserved exclusively for status chips (e.g., "Confirmed", "Arrived") to distinguish them from actionable buttons.

## Components

### Buttons
Primary buttons use the deep Primary Green (#0F5C4D) with white text. Secondary buttons use a Champagne Gold ghost style (Gold text, Gold border). Buttons should have a height of 48px for a substantial, premium feel.

### Cards
All cards must have a #FFFFFF background and a 16px corner radius. Padding within cards should be generous (24px minimum). Use subtle dividers in #F4F4F4 only when absolutely necessary to separate distinct data groups.

### Inputs & Selects
Input fields use a #FAF9F6 background with a 1px border that transitions from #EAF6EF to #0F5C4D on focus. The RTL alignment must ensure the label and icons are correctly positioned (icons on the left of text for RTL).

### Chips & Badges
Status indicators use the "Soft" variants of Green, Red, and Gold. Text within chips should be Semi-Bold and 12px for high legibility at small scales.

### Reservation Timeline
A custom component for this SaaS: A horizontal or vertical timeline using Champagne Gold for the "Current Time" indicator and Primary Green for active guest blocks. Use soft blurs on the edges of the timeline to indicate more content.