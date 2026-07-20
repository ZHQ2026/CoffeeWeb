---
name: Artisanal Hearth
colors:
  surface: '#fdf9f3'
  surface-dim: '#dddad4'
  surface-bright: '#fdf9f3'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f7f3ed'
  surface-container: '#f1ede7'
  surface-container-high: '#ebe8e2'
  surface-container-highest: '#e6e2dc'
  on-surface: '#1c1c18'
  on-surface-variant: '#4d444b'
  inverse-surface: '#31302d'
  inverse-on-surface: '#f4f0ea'
  outline: '#7e747c'
  outline-variant: '#cfc3cc'
  surface-tint: '#755377'
  primary: '#331736'
  on-primary: '#ffffff'
  primary-container: '#4a2c4d'
  on-primary-container: '#ba94bb'
  inverse-primary: '#e3b9e3'
  secondary: '#7d5700'
  on-secondary: '#ffffff'
  secondary-container: '#ffc55f'
  on-secondary-container: '#755100'
  tertiary: '#1b2500'
  on-tertiary: '#ffffff'
  tertiary-container: '#303b0f'
  on-tertiary-container: '#98a66f'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffd6fe'
  primary-fixed-dim: '#e3b9e3'
  on-primary-fixed: '#2c1030'
  on-primary-fixed-variant: '#5b3c5e'
  secondary-fixed: '#ffdeaa'
  secondary-fixed-dim: '#f5bd58'
  on-secondary-fixed: '#271900'
  on-secondary-fixed-variant: '#5f4100'
  tertiary-fixed: '#dbe9ac'
  tertiary-fixed-dim: '#bfcd92'
  on-tertiary-fixed: '#161f00'
  on-tertiary-fixed-variant: '#404b1e'
  background: '#fdf9f3'
  on-background: '#1c1c18'
  surface-variant: '#e6e2dc'
  fig-deep: '#4A2C4D'
  amber-glow: '#D9A441'
  paper-cream: '#FAF6F0'
  ink-black: '#221E1F'
typography:
  display-lg:
    fontFamily: Literata
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Literata
    fontSize: 36px
    fontWeight: '700'
    lineHeight: 42px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Literata
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
  headline-sm:
    fontFamily: Literata
    fontSize: 22px
    fontWeight: '600'
    lineHeight: 28px
  body-lg:
    fontFamily: Work Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Work Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-sm:
    fontFamily: Work Sans
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-caps:
    fontFamily: Work Sans
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.08em
  price-display:
    fontFamily: Literata
    fontSize: 18px
    fontWeight: '700'
    lineHeight: 24px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 4px
  gutter: 16px
  margin-mobile: 20px
  margin-desktop: auto
  max-width-content: 800px
  stack-sm: 8px
  stack-md: 24px
  stack-lg: 48px
---

## Brand & Style

The design system is built on a "Sophisticated Local" aesthetic—a blend of artisanal warmth and editorial precision. It mirrors the tactile reality of a neighborhood cafe that roasts its own beans and bakes its own bread. The brand personality is rooted in authenticity: it is plainspoken and grounded, yet possesses a dry, confident wit that avoids the clichés of typical coffee shop marketing.

The chosen style is **Minimalism with Tactile influences**. We prioritize heavy whitespace to let the rich, deep purple and warm amber accents provide high-impact focal points. The interface feels established and intentional, using high-quality typography to convey a sense of craft and reliability. It avoids digital-only flourishes in favor of a layout that feels like a well-printed physical menu or a boutique food journal.

## Colors

The palette is centered on a "Paper and Ink" philosophy. The default color mode is **light**, utilizing **Paper Cream (#FAF6F0)** as the primary surface color to reduce harsh contrast and provide a welcoming, organic feel. 

**Fig Deep (#4A2C4D)** serves as the primary brand color, used for headers, primary buttons, and structural elements. **Amber Glow (#D9A441)** is strictly an accent color; it is used for notifications, dietary markers, or small iconography to draw the eye without overwhelming the composition. It must never be used for body text to ensure maximum legibility against the cream background. All primary communication is rendered in **Ink Black (#221E1F)** for a classic, authoritative finish.

## Typography

This design system utilizes a high-contrast typographic pairing to balance tradition and utility. 

**Literata** is the headline serif. It provides "character" through its scholarly yet approachable curves, perfectly suited for a brand that values the process of roasting and baking. It is used for all major headings and price points to inject personality into the data.

**Work Sans** is the body typeface. It is professional, versatile, and highly legible even at small sizes. It provides a clean, neutral counterpoint to the more expressive serif, ensuring that functional information like addresses, hours, and menu descriptions are easily consumed.

On mobile, display sizes are scaled down to ensure the address and opening hours remain visible within the initial viewport.

## Layout & Spacing

The layout philosophy follows a **Single-Column Mobile-First** model. Everything is designed to stack vertically and elegantly, ensuring a seamless experience for a "stranger on a phone." 

For desktop, we transition to a **Fixed Grid** centered in the viewport with a maximum content width of 800px. This maintains the "menu" feel and prevents line lengths from becoming unreadable. While the brief allows for a maximum of two columns for the Menu and Catering packages on desktop, the overall rhythm remains narrow and focused.

Spacing follows a 4px base unit. Margins are generous to emphasize the "Minimalist" brand style, creating a sense of calm and unhurried service.

## Elevation & Depth

To maintain the "Paper" aesthetic, the design system avoids heavy shadows and faux-3D effects. Depth is conveyed primarily through **Tonal Layers** and **Low-Contrast Outlines**.

- **Surfaces:** Use the primary Paper Cream (#FAF6F0) for the main background. Secondary surfaces (like cards or menu sections) may use a slightly darker tint or a 1px border in Fig Deep at 10% opacity.
- **Shadows:** Only used for primary call-to-action buttons. These are "Ambient Shadows"—low-offset, highly diffused, and tinted with the Fig Purple to feel like the button is physically resting on the paper.
- **Interactions:** Hover states on desktop should involve a subtle shift in background tone rather than a lift, maintaining the flat, editorial integrity of the system.

## Shapes

The shape language is **Soft (0.25rem)**. This subtle rounding of corners on buttons, cards, and images removes the clinical "sharpness" of a digital interface while avoiding the overly playful or "bubbly" feel of highly rounded components. It suggests a handcrafted quality—like the slightly softened edges of a printed business card or a wooden countertop. 

Photography should follow this rule, utilizing `rounded-lg` (0.5rem) to feel like physical prints placed on the page.

## Components

### Buttons
- **Primary Call to Action:** Solid **Fig Deep (#4A2C4D)** background with Paper Cream text. Use for "Find us" and "Order catering." These should be full-width on mobile to be easily tappable.
- **Secondary Links:** Text-only in Fig Deep with a 1px underline. These are the "plain" links referred to in the brief.

### Menu Items
- Layout items as a single column list. 
- Use **Literata** for the item name and price, and **Work Sans** for the description. 
- **Dietary Markers (V, VG, GF):** Small, Amber Glow (#D9A441) badges with 12px Work Sans bold text.

### Cards (Catering & Profiles)
- Use a 1px border of Fig Deep at 10% opacity. 
- No heavy shadows; use padding (stack-md) to create internal hierarchy.
- For catering packages, the price should be the most prominent element after the title.

### Input Fields / Forms
- Since the catering link opens an email, no complex forms are required. However, any interactive elements should use a 1px border in Fig Deep and a Paper Cream background.

### Footer
- The footer is a solid block of Fig Deep with Paper Cream text. It must be structured clearly for quick reference of hours and address, using the `body-sm` typography level.