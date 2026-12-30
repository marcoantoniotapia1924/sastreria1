---
name: Sastre 1
colors:
  surface: '#fcf9f8'
  surface-dim: '#dcd9d9'
  surface-bright: '#fcf9f8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f6f3f2'
  surface-container: '#f0eded'
  surface-container-high: '#eae7e7'
  surface-container-highest: '#e4e2e1'
  on-surface: '#1b1c1c'
  on-surface-variant: '#44474c'
  inverse-surface: '#303030'
  inverse-on-surface: '#f3f0f0'
  outline: '#75777d'
  outline-variant: '#c5c6cd'
  surface-tint: '#535f74'
  primary: '#000000'
  on-primary: '#ffffff'
  primary-container: '#101c2e'
  on-primary-container: '#79849b'
  inverse-primary: '#bbc7df'
  secondary: '#755a23'
  on-secondary: '#ffffff'
  secondary-container: '#fed894'
  on-secondary-container: '#785c26'
  tertiary: '#000000'
  on-tertiary: '#ffffff'
  tertiary-container: '#1c1c18'
  on-tertiary-container: '#86847e'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d7e3fc'
  primary-fixed-dim: '#bbc7df'
  on-primary-fixed: '#101c2e'
  on-primary-fixed-variant: '#3c475b'
  secondary-fixed: '#ffdea6'
  secondary-fixed-dim: '#e6c180'
  on-secondary-fixed: '#271900'
  on-secondary-fixed-variant: '#5b430d'
  tertiary-fixed: '#e6e2db'
  tertiary-fixed-dim: '#c9c6c0'
  on-tertiary-fixed: '#1c1c18'
  on-tertiary-fixed-variant: '#484742'
  background: '#fcf9f8'
  on-background: '#1b1c1c'
  surface-variant: '#e4e2e1'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 56px
    fontWeight: '500'
    lineHeight: 64px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 36px
    fontWeight: '500'
    lineHeight: 42px
    letterSpacing: -0.015em
  headline-lg:
    fontFamily: Playfair Display
    fontSize: 40px
    fontWeight: '500'
    lineHeight: 48px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 28px
    fontWeight: '500'
    lineHeight: 34px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '400'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-sm:
    fontFamily: Playfair Display
    fontSize: 24px
    fontWeight: '400'
    lineHeight: 32px
    letterSpacing: 0em
  title-lg:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '500'
    lineHeight: 28px
    letterSpacing: 0em
  title-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '600'
    lineHeight: 24px
    letterSpacing: 0.01em
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
    letterSpacing: 0em
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 26px
    letterSpacing: 0em
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 22px
    letterSpacing: 0.01em
  label-lg:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
    letterSpacing: 0.08em
  label-md:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.1em
  label-sm:
    fontFamily: Inter
    fontSize: 11px
    fontWeight: '600'
    lineHeight: 14px
    letterSpacing: 0.12em
spacing:
  gutter: 1.5rem
  margin: 2rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 1rem
  space-lg: 2rem
  space-xl: 4rem
---

## Brand & Style

This design system establishes a sober, masculine, and timeless editorial aesthetic for a luxury made-to-measure men's tailoring house in Lima, Peru. The visual language balances **Minimalism** with classic **Editorial** restraint: generous whitespace, disciplined typographic hierarchy, and tactile warmth that evokes bespoke suiting fabrics and architectural precision.

- **Target Audience:** Discerning gentlemen seeking bespoke tailoring, valuing heritage craftsmanship, understated elegance, and personalized service.
- **Emotional Response:** Quiet confidence, authority, warmth, and unhurried luxury.
- **Visual Direction:** Crisp structural alignment, high-contrast focal points, and an absence of decorative clutter. Every element is given room to breathe, allowing photography of cloth, stitching, and silhouette to command attention.

## Colors

The palette is anchored in warm light surfaces contrasted against deep midnight blue and restrained metallic gold accents.

- **Ivory (`#F7F3EC`):** Default page canvas and primary light surface. Provides a warm, paper-like backdrop that softens high-contrast typography.
- **Midnight Blue (`#0F1B2D`):** Primary dark surface and brand anchor. Used for dark editorial bands, navigation headers, footers, and secondary interactive states. On `#0F1B2D` surfaces, use `#F7F3EC` for primary text and `#B8975A` for accents.
- **Soft Gold (`#B8975A`):** Reserved for primary CTA buttons, active state indicators, and subtle luxury accents (such as hairline dividers or monograms). Never use gold for large background fills or body text.
- **Charcoal Gray (`#2D2D2D`):** Primary body copy and UI text on light surfaces, offering high legibility without the harshness of pure black.
- **Hairline & Muted Tints:** Use `#2D2D2D` at 12% opacity for subtle structural borders on light surfaces, and `#F7F3EC` at 15% opacity for dividers on midnight blue surfaces.

## Typography

The typographic system pairs the classic editorial authority of **Playfair Display** with the clean, functional precision of **Inter**.

- **Editorial Headings:** Use `Playfair Display` for all display titles, section headers, and editorial callouts. Maintain tight tracking (`-0.01em` to `-0.02em`) on large sizes to preserve a tailored, print-inspired silhouette.
- **Body & UI:** Use `Inter` for all body copy, navigation, form controls, and metadata. Line heights are deliberately generous (`26px` on `16px` body) to reinforce the unhurried editorial rhythm.
- **Uppercase Labels:** `label-lg`, `label-md`, and `label-sm` should be rendered in uppercase with wide letter spacing (`0.08em`–`0.12em`) for category tags, button text, and section kickers.
- **Responsive Scaling:** Switch from `display-lg` and `headline-lg` to their `-mobile` counterparts below `768px` to prevent awkward line wrapping on smaller viewports.

## Layout & Spacing

The layout uses a **12-column fluid grid** with generous outer margins and disciplined vertical rhythm, ensuring editorial content never feels crowded.

- **Desktop (`>= 1024px`):** 12-column grid with `1.5rem` (`24px`) gutters and minimum `2rem` (`32px`) outer margins, expanding to center content within a `1320px` max-width container. Primary editorial sections are separated by `space-xl` (`4rem`) or greater.
- **Tablet (`768px – 1023px`):** 8-column grid with `1.5rem` gutters and `2rem` margins. Multi-column editorial spreads collapse to 2-column or 1-column asymmetrical layouts.
- **Mobile (`< 768px`):** 4-column grid with `1rem` (`16px`) gutters and `1.25rem` (`20px`) margins. Vertical section padding scales down to `space-lg` (`2rem`) to maintain scannability.

## Elevation & Depth

This design system rejects drop shadows in favor of **low-contrast outlines** and **tonal surface layering**, preserving the crisp, tactile feel of fine stationery and editorial print.

- **Tonal Layering:** Hierarchy is primarily established by alternating between warm ivory (`#F7F3EC`) and deep midnight blue (`#0F1B2D`) bands.
- **Ghost Borders:** Cards, input fields, and structural containers use `1px` solid borders at low opacity (`rgba(45, 45, 45, 0.14)` on light surfaces; `rgba(247, 243, 236, 0.18)` on dark surfaces) rather than elevation shadows.
- **Overlapping & Sticky Elements:** Floating navigation bars or modal drawers rely on solid `#0F1B2D` or `#F7F3EC` fills paired with a crisp `1px` border to separate from underlying content.

## Shapes

The shape language is **Sharp (`0px` roundedness)** across all containers, buttons, cards, and form inputs. Crisp 90-degree corners reinforce the architectural precision of bespoke tailoring and classic editorial print. Circular shapes are reserved strictly for radio buttons and fabric swatch previews.

## Components

- **Buttons:**
  - *Primary CTA:* Solid soft gold (`#B8975A`) background with midnight blue (`#0F1B2D`) uppercase `label-lg` text, `0px` radius, and generous horizontal padding (`space-lg`). Hover state darkens slightly or shifts to `#0F1B2D` with `#F7F3EC` text.
  - *Secondary:* Solid `#0F1B2D` background with `#F7F3EC` text, or a `1px` `#0F1B2D` outline with transparent background.
- **Editorial Cards:** Sharp `0px` corners, `1px` ghost border, and `space-lg` internal padding. Pair full-bleed photography with `Playfair Display` titles and `Inter` metadata below.
- **Chips & Tags:** Rectangular (`0px` radius) with `1px` hairline border, `label-sm` uppercase text, and `space-xs` vertical / `space-sm` horizontal padding. Active filters invert to `#0F1B2D` fill with `#F7F3EC` text.
- **Lists:** Clean vertical stacks separated by `1px` horizontal hairlines (`rgba(45, 45, 45, 0.12)`) with `space-md` vertical padding per row.
- **Input Fields:** Minimalist rectangular fields (`0px` radius) or bottom-border-only editorial inputs with `1px` `#2D2D2D` (30% opacity) borders, transitioning to `#0F1B2D` or `#B8975A` on focus.
- **Checkboxes & Radio Buttons:** Sharp `0px` square checkboxes and circular radio buttons with `1.5px` `#0F1B2D` strokes; selected states fill with `#0F1B2D` and an ivory (`#F7F3EC`) indicator.
- **Tailoring-Specific Components:**
  - *Fabric Swatch Picker:* Grid of square (`0px` radius) cloth thumbnails with a `2px` `#B8975A` outer frame and `2px` offset gap when selected.
  - *Appointment Booking Bar:* A sticky or inline `#0F1B2D` horizontal bar featuring `Playfair Display` prompts and a high-contrast `#B8975A` primary CTA.