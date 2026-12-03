# Positivus Project Rules & Directives

These rules are non-negotiable and must be adhered to at all stages of development.

---

## 1. Architecture

- **Semantic HTML5**: Use semantic elements (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<details>`, `<summary>`, `<aside>`, `<footer>`, `<figure>`, `<figcaption>`) throughout.
- **Modern CSS3**: Write clean, modern CSS utilizing CSS Custom Properties (variables), CSS Grid, and Flexbox for all layout structures.
- **Separation of Concerns**: All styling must live exclusively in `style.css`. No inline `style="..."` attributes or inline event handlers (`onclick`, `onsubmit`, etc.) allowed in markup.
- **Lightweight & Understandable**: Avoid bloat, unnecessary wrapping divs, and over-complicated selectors. Keep specificity low and predictable using BEM-like naming (`.block`, `.block__element`, `.block--modifier`).
- **DRY Styling**: Maintain unified utility and component classes to avoid styling duplication.

---

## 2. Visual Design

- **Figma Precision**: Match the supplied Figma design specifications with pixel-level fidelity.
- **Core Color Palette**:
  - Lime Green: `#B9FF66` (`--color-lime: #B9FF66`)
  - Dark Charcoal: `#191A23` (`--color-dark: #191A23`)
  - Light Gray: `#F3F3F3` (`--color-light: #F3F3F3`)
  - White: `#FFFFFF` (`--color-white: #FFFFFF`)
  - Accent Dark: `#292A32` (`--color-dark-alt: #292A32`)
- **Tokens & Variables**: Establish reusable CSS custom properties for colors, typography, border-radius, shadows, transitions, and container widths.
- **Consistent Borders & Shadows**:
  - Signature Card Border: `1px solid #191A23`
  - Signature Flat Shadow: `box-shadow: 0px 5px 0px #191A23`
  - Corner Radii: `45px` (cards/containers), `14px` (buttons, inputs, callout cards), `7px` (badges/pills).
- **Visual Hierarchy**: Maintain consistent vertical rhythm, typographic scale, and section spacing.

---

## 3. Accessibility

- **Alt Text**: Provide meaningful, context-rich `alt` attributes for all informative images; use empty `alt=""` and `aria-hidden="true"` for purely decorative icons.
- **Focus Indicators**: Ensure distinct, high-contrast `:focus-visible` styles on all interactive elements (links, buttons, inputs, summaries).
- **Heading Order**: Strictly follow sequential heading hierarchy (`h1` -> `h2` -> `h3`) with no skipped levels.
- **Form Association**: Explicitly pair every `<label>` with its input using `for` and `id` attributes.
- **Interactive Controls**: Ensure keyboard accessibility (tabbing, Enter, Space) for all navigation links, accordions, carousel pagination anchors, and buttons. No inert or non-functional controls allowed.
- **Contrast Ratios**: Maintain WCAG AA compliance (4.5:1 for body text, 3:1 for large headings and graphical controls).

---

## 4. Responsive Design & Layout Rigor

- **Mobile-First Foundation**: Structure CSS with a mobile-first or robust responsive strategy utilizing fluid layouts (`clamp()`, percentages, `fr` units).
- **Zero Document Overflow**: Do NOT apply `overflow-x: hidden` to `html` or `body` to mask layout defects. Fix root causes of unwanted overflow with disciplined box-sizing, max-widths, and `min-width: 0` constraints.
- **Intentional Scrolling Only**: Horizontal scroll containers (`overflow-x: auto`) are permitted solely on designated scroll-snap components (such as carousels).
- **Comprehensive Viewport Testing**: Validate layout behavior across 320px, 360px, 390px, 430px (Figma mobile), 768px (tablet portrait), 1024px (tablet landscape), 1440px (Figma desktop), and widescreen (1920px+).
- **Image Scaling**: All images must feature `max-width: 100%; height: auto; display: block;`.

---

## 5. Technology Restrictions

- **NO JavaScript**: Never create `.js` files, insert `<script>` tags, or use inline event attributes (`onclick`, `onsubmit`, etc.). No exceptions.
- **NO External CDN Fonts or Libraries**: All fonts and assets must be hosted locally in `assets/`.
- **NO Frameworks**: No React, Vue, Angular, Svelte, or similar frameworks.
- **NO CSS Frameworks**: No Tailwind, Bootstrap, Bulma, Foundation, or third-party CSS bundles.
- **NO External JS UI/Icon Libraries**: No FontAwesome JS kits, no external script-based icon loaders.
- **NO Build Dependencies**: Zero npm packages, Webpack, Vite, Parcel, or PostCSS build requirements. Pure native browser runtime only.

---

## 6. Asset Management

- **Local Storage**: All website assets and font files must reside locally inside the `assets/` directory.
- **No Hotlinking**: Never link images, fonts, or media to third-party CDNs or remote URLs.
- **Documentation**: Document all asset sources, file paths, formats, and licenses in `ASSETS.md`.
- **Vector Preference**: Use clean local SVG assets for all vector graphics, brand logos, badges, and icons.

---

## 7. Forms and Functionality

- **Native HTML5 Validation**: Implement native form controls (`type="email"`, `type="text"`, `required`, placeholder validation, `minlength`).
- **Pure HTML/CSS Interactions**:
  - Mobile navigation built using semantic `<details>` and `<summary>` elements.
  - Working Process accordion built with semantic `<details>` and `<summary>` elements.
  - Testimonial and case-study navigation utilizing CSS Scroll Snap with functional anchor link controls.
- **Transparent Form Handling**: Forms must use standard `action="#"` and `method="get"` without inline event handlers, clearly documenting frontend demonstration mode.
