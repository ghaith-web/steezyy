---
name: STEEZ Portfolio
colors:
  surface: '#13140f'
  surface-dim: '#13140f'
  surface-bright: '#3a3934'
  surface-container-lowest: '#0e0e0a'
  surface-container-low: '#1c1c17'
  surface-container: '#20201b'
  surface-container-high: '#2a2a25'
  surface-container-highest: '#353530'
  on-surface: '#e5e2da'
  on-surface-variant: '#e4beb6'
  inverse-surface: '#e5e2da'
  inverse-on-surface: '#31312b'
  outline: '#ab8982'
  outline-variant: '#5b403b'
  surface-tint: '#ffb4a5'
  primary: '#ffb4a5'
  on-primary: '#650b00'
  primary-container: '#ff5636'
  on-primary-container: '#580900'
  inverse-primary: '#b82003'
  secondary: '#e5c281'
  on-secondary: '#412d00'
  secondary-container: '#5b430e'
  on-secondary-container: '#d2b172'
  tertiary: '#c8c6c5'
  on-tertiary: '#313030'
  tertiary-container: '#929090'
  on-tertiary-container: '#2a2a2a'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#ffdad3'
  primary-fixed-dim: '#ffb4a5'
  on-primary-fixed: '#3e0400'
  on-primary-fixed-variant: '#8e1400'
  secondary-fixed: '#ffdea4'
  secondary-fixed-dim: '#e5c281'
  on-secondary-fixed: '#261900'
  on-secondary-fixed-variant: '#5b430e'
  tertiary-fixed: '#e5e2e1'
  tertiary-fixed-dim: '#c8c6c5'
  on-tertiary-fixed: '#1c1b1b'
  on-tertiary-fixed-variant: '#474746'
  background: '#13140f'
  on-background: '#e5e2da'
  surface-variant: '#353530'
typography:
  display-xl:
    fontFamily: epilogue
    fontSize: 120px
    fontWeight: '800'
    lineHeight: 110px
    letterSpacing: -0.04em
  headline-lg:
    fontFamily: epilogue
    fontSize: 64px
    fontWeight: '700'
    lineHeight: 72px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: epilogue
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  body-lg:
    fontFamily: manrope
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: manrope
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-caps:
    fontFamily: manrope
    fontSize: 12px
    fontWeight: '700'
    lineHeight: 16px
    letterSpacing: 0.1em
spacing:
  unit: 8px
  container-max: 1440px
  gutter: 24px
  margin-edge: 48px
  section-gap: 160px
---

## Brand & Style

This design system is built for a high-end, cinematic photography and videography portfolio that prioritizes visual impact and editorial precision. The brand personality is raw, professional, and unapologetically bold. It targets premium clients in fashion, music, and commercial film who value "steez"—a combination of style and ease.

The aesthetic blends **High-Contrast Bold** with **Editorial Minimalism**. It mimics the physical layout of a high-fashion lookbook or a cinematic storyboard, utilizing aggressive typography and stark color contrasts. The atmosphere is intentionally dark to allow photography and video content to "pop" against the deep blacks, while thick accent outlines and floating graphical elements (like film strips and camera HUDs) provide a tactile, technical feel.

## Colors

The palette is anchored in a "True Dark" environment, using `#050505` to ensure maximum depth on OLED displays. The primary accent, a high-energy **Orange-Red (#E64224)**, serves as the "Director's Mark"—used for critical call-to-actions, thick image outlines, and active states. 

A secondary **Champagne Gold (#C9A86A)** provides a luxury counterpoint, reserved for metadata, badges, and "Premium" service indicators. Typography utilizes an off-white **Cream (#F5F2EA)** to reduce eye strain and add a vintage paper-like quality to the digital layout. Borders and grid lines are kept subtle in dark charcoal to maintain structure without breaking the cinematic immersion.

## Typography

This design system uses a high-contrast typographic pairing. **Epilogue** is used for headlines to provide a geometric, distinctive editorial feel. For the most impactful sections, "Display-XL" headers should be used with tight kerning to mimic magazine covers.

**Manrope** serves as the functional workhorse for body copy and technical metadata. It is refined and balanced, ensuring that even dense gear lists or project descriptions remain legible. A special "Label-Caps" style is used for categorization and technical specs, often paired with the secondary Gold accent to denote high-value details.

## Layout & Spacing

The layout follows a **Fixed Grid** philosophy inspired by editorial print design. A strict 12-column grid is utilized, but elements are encouraged to "break" the grid through collage-style overlays. 

Large-scale "Section Gaps" of 160px are used to create breathing room between major projects, ensuring the user focuses on one "scene" at a time. Photography should be presented in varying aspect ratios (21:9, 4:3, 1:1) to mimic a film-strip contact sheet. Grid textures (1px lines) should be tiled across the background of secondary sections to reinforce the technical, "behind-the-scenes" aesthetic.

## Elevation & Depth

This design system rejects traditional shadows in favor of **Tonal Layering** and **Bold Outlines**. Depth is established through the following hierarchy:

1.  **Level 0 (Floor):** The `#050505` main background.
2.  **Level 1 (Surface):** Card backgrounds and secondary containers at `#111111` or `#181818`.
3.  **Level 2 (The Cutout):** Photography and key visuals "float" above the surface, characterized by a **3px solid #E64224 (Orange-Red) border**.
4.  **Level 3 (Overlays):** Floating film strips, camera HUD icons (ISO, Aperture), and social badges. These elements use high-contrast cream or gold and sit at the highest visual z-index.

Glassmorphism is used sparingly, only for navigation bars (80% opacity `#050505` with 20px blur) to keep the focus on the content underneath.

## Shapes

The shape language is strictly **Sharp (0px)**. To maintain the professional, cinematic look, all buttons, image containers, and cards feature hard 90-degree corners. This evokes the feeling of film frames, viewfinders, and architectural precision. The only exceptions are specific iconography and "social badges" which may utilize circular forms to stand out as "floating" stickers on the rigid grid.

## Components

### Buttons
Primary buttons are solid rectangles of **#E64224** with black text. Secondary buttons use a **1px #2A2A2A** border with a hover state that triggers the **#C9A86A (Gold)** border. All transitions must be instantaneous (0.1s) to feel like a camera shutter.

### Cards & Projects
Cards use the `#181818` background. When hovered, the image within the card should scale slightly (1.05x) and reveal a thick Orange-Red outline. Metadata (Year, Role) should be displayed in the Gold accent using the "Label-Caps" typography.

### Cutout Overlays
A signature element of this design system: certain photos should be "cut out" from their backgrounds and placed over the grid texture, outlined with a 4px #E64224 stroke to create a collage effect.

### Input Fields
Inputs are minimal: a single bottom-border of `#2A2A2A` that turns into the Orange-Red accent when focused. Labels always sit above the input in "Label-Caps."

### Social Badges
Floating "stickers" or circular badges that follow the scroll at different speeds (parallax), used for @_steez.yy_ handles or "Available for Hire" status. These use the Gold accent to feel like "awards."