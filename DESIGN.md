---
name: Vitality Pro
colors:
  surface: '#fcf9f8'
  surface-dim: '#dcd9d9'
  surface-bright: '#fcf9f8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f6f3f2'
  surface-container: '#f0eded'
  surface-container-high: '#eae7e7'
  surface-container-highest: '#e5e2e1'
  on-surface: '#1c1b1b'
  on-surface-variant: '#4c4451'
  inverse-surface: '#313030'
  inverse-on-surface: '#f3f0ef'
  outline: '#7d7483'
  outline-variant: '#cec2d3'
  surface-tint: '#7c41b1'
  primary: '#520f87'
  on-primary: '#ffffff'
  primary-container: '#6b2fa0'
  on-primary-container: '#daafff'
  inverse-primary: '#deb7ff'
  secondary: '#006d33'
  on-secondary: '#ffffff'
  secondary-container: '#75f999'
  on-secondary-container: '#007236'
  tertiary: '#5a0087'
  on-tertiary: '#ffffff'
  tertiary-container: '#7524a4'
  on-tertiary-container: '#e2acff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#f1dbff'
  primary-fixed-dim: '#deb7ff'
  on-primary-fixed: '#2d0050'
  on-primary-fixed-variant: '#632598'
  secondary-fixed: '#78fc9c'
  secondary-fixed-dim: '#5adf82'
  on-secondary-fixed: '#00210b'
  on-secondary-fixed-variant: '#005225'
  tertiary-fixed: '#f5d9ff'
  tertiary-fixed-dim: '#e5b4ff'
  on-tertiary-fixed: '#30004b'
  on-tertiary-fixed-variant: '#6c189b'
  background: '#fcf9f8'
  on-background: '#1c1b1b'
  surface-variant: '#e5e2e1'
typography:
  display:
    fontFamily: Manrope
    fontSize: 48px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Manrope
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-lg-mobile:
    fontFamily: Manrope
    fontSize: 28px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Manrope
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Hanken Grotesk
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Hanken Grotesk
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-md:
    fontFamily: Hanken Grotesk
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.2'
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
  xs: 4px
  sm: 12px
  md: 24px
  lg: 48px
  xl: 80px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 64px
---

## Brand & Style

The design system is engineered for a health-conscious audience that values both scientific expertise and physical energy. The brand personality is **Expert, Energetic, and Approachable**. 

The visual style follows a **Modern Corporate** aesthetic with **Glassmorphic** accents. It balances the stability of medical professionalism with the vibrant kinetics of sports performance. The UI utilizes generous whitespace to reduce cognitive load, ensuring that complex nutritional data and supplement facts remain digestible and clear. The emotional response should be one of confidence, vitality, and premium quality.

## Colors

The palette is strategically split between two poles: **Trust (Purple)** and **Vitality (Green)**. 

- **Primary Purple (#6B2FA0):** Used for primary branding, high-level navigation, and call-to-action buttons to signal authority and premium quality.
- **Secondary Green (#00A651):** Reserved for "Action" states, health benefits, price tags, and "In Stock" indicators to evoke freshness and natural energy.
- **Background Tints:** Soft tints are used to differentiate content sections (e.g., Soft Green for product reviews/health tips, Soft Purple for user account/loyalty areas).
- **Text:** High-contrast off-black (#1A1A1A) ensures maximum readability for nutritional information.

## Typography

This design system utilizes two high-performance sans-serifs. **Manrope** is used for headings to provide a modern, technical, and energetic feel through its geometric structure. **Hanken Grotesk** is used for body and labels to ensure maximum legibility and a friendly, professional tone.

Headlines should be bold and tightly spaced to convey strength. Body text never drops below 16px to maintain accessibility for users who may be viewing the interface while active or on the move.

## Layout & Spacing

The system employs a **12-column fluid grid** for desktop and a **4-column grid** for mobile. 

- **Whitespace:** High margins (xl/80px) are used between major sections to emphasize the "Clean" brand value.
- **Rhythm:** An 8px baseline grid ensures vertical consistency. 
- **Containers:** Content is housed in a max-width container of 1280px to maintain line-length readability on ultra-wide monitors. 
- **Mobile:** Margins shrink to 16px, and components like product cards transition to a single or dual-column stacked layout.

## Elevation & Depth

Visual hierarchy is established through a combination of **Glassmorphism** and **Soft Tonal Shadows**.

- **Navigation:** Top bars and floating menus use a backdrop-blur (20px) with a semi-transparent white fill (opacity 80%). A 1px white border (10% opacity) provides definition.
- **Cards:** Product and information cards use a subtle "Ambient Shadow"—low-density, 12% opacity of the Primary Purple—to create a "lifted" effect without feeling heavy.
- **Interactions:** On hover, elements should increase their shadow spread and slightly scale (1.02x) over a 0.3s cubic-bezier transition to provide a tactile, responsive feel.

## Shapes

The shape language is defined by **Softened Geometry**. 

Standard elements like buttons and input fields use a **0.5rem (8px)** radius. Larger structural containers, such as product cards and promotional banners, use **rounded-lg (16px)** or **rounded-xl (24px)** to reinforce the approachable and friendly brand personality. Icons should follow a 2px stroke weight with rounded caps and joins to match the UI's curvature.

## Components

- **Buttons:** Primary buttons use a solid Purple fill with white text. Secondary buttons use a Green outline with 1px thickness. Both feature a 0.3s transition on hover, shifting to a slightly lighter tint.
- **Chips/Badges:** Use for supplement categories (e.g., "Vegan", "High Protein"). These utilize the "Soft Purple" or "Soft Green" background with high-contrast text.
- **Cards:** Product cards must include a generous 24px internal padding. The price is always displayed in Secondary Green bold text.
- **Input Fields:** Use a light grey border (1px) that transitions to Primary Purple on focus. Error states use a soft red tint, never sacrificing the rounded-md shape.
- **Glass Navigation:** Sticky headers must use `backdrop-filter: blur(12px)` to ensure content underneath doesn't interfere with menu legibility.
- **Progressive Disclosures:** For nutritional facts and ingredients, use accordions with smooth height transitions to keep the interface clean while allowing for deep-dive information.