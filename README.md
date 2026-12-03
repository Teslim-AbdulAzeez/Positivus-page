# Positivus — Digital Marketing Agency Landing Page

A pixel-accurate, production-quality implementation of the **Positivus Digital Marketing Agency** landing page, built strictly with **pure HTML5 and CSS3** (zero JavaScript, zero frameworks, and 100% locally hosted assets).

---

## 1. Project Description

Positivus is a responsive digital marketing agency landing page featuring a modern neo-brutalist aesthetic: high-contrast `#191A23` dark charcoal borders, flat solid card shadows (`0px 5px 0px #191A23`), `#B9FF66` lime-green accent badges and surfaces, `#F3F3F3` light-gray cards, `45px` rounded corners, and the variable **Space Grotesk** typeface.

Built as a frontend engineering capstone project, the implementation prioritizes:
- Faithful replication of the supplied Figma desktop (`1440px`) and mobile (`430px`) designs.
- Semantic HTML5 document structure and WCAG AA accessibility.
- Maintainable BEM-inspired CSS3 architecture with reusable design tokens.
- Full multi-breakpoint responsiveness (`320px` through `1920px+`) with zero unwanted horizontal overflow.

---

## 2. Technologies Used

This project uses **pure HTML5 and CSS3 only**:

- **HTML5**: Semantic landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`), native `<details>`/`<summary>` interactive disclosures, and native HTML5 form constraint validation.
- **CSS3**: Custom Properties (`:root` tokens), CSS Grid, Flexbox, CSS Scroll Snap (`scroll-snap-type`), `:target` / `:has()` state styling, `@font-face` local font loading, and `@media (prefers-reduced-motion: reduce)`.
- **Zero JavaScript**: No `.js` files, no `<script>` tags, and no inline event handlers (`onclick`, `onsubmit`, etc.).
- **Zero External Dependencies**: No CSS frameworks (Tailwind/Bootstrap), no build tools, no npm packages, and no remote CDN fonts or icon libraries.

---

## 3. Features Implemented

- **Header & Responsive Navigation**: Positivus star-flower brand mark, section navigation links (`About us`, `Services`, `Use Cases`, `Pricing`, `Blog`), outlined `Request a quote` CTA, and a keyboard-accessible `<details>`/`<summary>` mobile drawer with animated hamburger-to-close icon.
- **Hero Section**: Two-column desktop layout with `Navigating the digital landscape for success` H1, lead copy, `Book a consultation` CTA, and megaphone illustration (automatically reordered between headline and copy on mobile).
- **Client Logos Bar**: Monochrome grayscale partner logos (Amazon, Dribbble, HubSpot, Notion, Netflix, Zoom) with responsive grid wrapping on tablet and mobile.
- **Services Grid**: Six service cards (`Search engine optimization`, `Pay-per-click advertising`, `Social Media Marketing`, `Email Marketing`, `Content Creation`, `Analytics and Tracking`) alternating light gray, lime green, and dark charcoal surfaces with stacked pill badges and vector illustrations.
- **CTA Banner**: Rounded light-gray `Let's make things happen` callout block with `Get your free proposal` CTA and overlapping graphic on desktop.
- **Case Studies**: Dark charcoal 3-column summary block with vertical dividers on desktop, adapting to swipeable scroll-snap cards on tablet portrait and mobile.
- **Working Process Accordion**: Six numbered steps (`01`–`06`) built with native `<details>`/`<summary>`. Step `01` starts expanded in lime green; steps `02`–`06` start collapsed in light gray with CSS-drawn `+`/`−` toggle indicators.
- **Team Section**: Six member cards in a 3-column desktop / 2-column tablet / 1-column mobile grid with flower-masked portraits, LinkedIn links, divider lines, bios, and a `See all team` CTA.
- **Testimonials Carousel**: Dark container featuring `#B9FF66`-bordered speech bubbles with downward tails, CSS Scroll Snap horizontal swiping, and functional `:target`-based arrow and star pagination anchor links.
- **Contact Form**: Rounded light-gray container with custom `Say Hi` / `Get a Quote` radio controls, Name/Email/Message inputs with native HTML5 validation, demonstration disclaimer, and starburst accent artwork.
- **Footer**: Dark top-rounded footer with white brand logo, navigation links, social icons (LinkedIn, Facebook, Twitter), placeholder contact info, newsletter subscription form, and copyright notice.

---

## 4. Project Directory Structure

```text
POSIVITUS/
├── assets/
│   ├── favicon.svg/
│   │   └── positivus.svg                # Primary black brand logo with star mark
│   ├── fonts/
│   │   └── space-grotesk-variable.woff2 # Local Space Grotesk variable font (300–700)
│   ├── images/
│   │   ├── Illustration.png             # Hero megaphone illustration (1201×1030)
│   │   ├── contact.png                  # CTA banner character illustration (718×789)
│   │   ├── Mask group.png               # Contact section sunburst graphic (1300×1297)
│   │   ├── optimization.svg             # Service card 01 (SEO)
│   │   ├── advertising.svg              # Service card 02 (PPC)
│   │   ├── marketing.svg                # Service card 03 (Social Media)
│   │   ├── email.svg                    # Service card 04 (Email)
│   │   ├── content.svg                  # Service card 05 (Content)
│   │   ├── analytics.svg                # Service card 06 (Analytics)
│   │   └── team-01.png .. team-06.png   # Pre-masked team portraits
│   └── logos/
│       ├── amazon.svg                   # Partner logo: Amazon
│       ├── dribble.svg                  # Partner logo: Dribbble
│       ├── hubSpot.svg                  # Partner logo: HubSpot
│       ├── netFlix.svg                  # Partner logo: Netflix
│       ├── notion.svg                   # Partner logo: Notion
│       ├── zoom.svg                     # Partner logo: Zoom
│       ├── Vector01.svg                 # Charcoal 8-point decorative star
│       └── Vector02.svg                 # Lime-green 8-point star / Favicon
├── .gitignore                           # Excludes design-reference/ & OS metadata
├── AGENTS.md                            # Non-negotiable architectural and coding rules
├── ASSETS.md                            # Full asset inventory, paths, and licences
├── design-audit.md                      # Design audit, extracted tokens, and breakpoints
├── index.html                           # Pure semantic HTML5 document (root entry)
├── style.css                            # Production CSS3 stylesheet
└── README.md                            # Project documentation
```

*(Note: `design-reference/` is kept locally for QA comparison only and is excluded from the public repository and GitHub Pages deployment via `.gitignore`.)*

---

## 5. Instructions for Running Locally

Because the site uses pure HTML5, CSS3, and local assets with zero build steps, you can preview it immediately:

1. **Open Directly in Browser**:
   Open `index.html` in Google Chrome, Microsoft Edge, Mozilla Firefox, or Safari.

2. **Serve via Local Static HTTP Server (Recommended)**:
   ```bash
   # Using Python 3
   python -m http.server 8080

   # Or using Node.js
   npx http-server . -p 8080
   ```
   Then visit `http://localhost:8080`.

---

## 6. Asset Credits and Licences

All project assets are hosted locally in `assets/` and documented in detail in [ASSETS.md](ASSETS.md):

- **Design Concept & Exported Graphics**: Based on the *Positivus Landing Page* Figma Community design (illustrations, service SVGs, masked team portraits, and brand marks stored locally in `assets/images/`, `assets/logos/`, and `assets/favicon.svg/positivus.svg`).
- **Typography**: **Space Grotesk** variable font (`assets/fonts/space-grotesk-variable.woff2`), licensed under the **SIL Open Font License (OFL)**.
- **UI & Social Icons**: Hand-authored inline SVGs directly in `index.html` (arrows, footer white wordmark, social icons, and carousel stars) with zero third-party icon dependencies.

---

## 7. Deployment Information

This project is structured for zero-config static hosting on **GitHub Pages**:

- **Entry Point**: `index.html` at the repository root (`/`).
- **Branch**: `main`
- **Deployment Source**: Deploy from a branch -> `main` -> `/ (root)`.
- **Relative Paths**: All CSS, font, logo, and image references use relative paths (`style.css`, `assets/...`) so the site works seamlessly under both root domains and GitHub Pages project subpaths (`/positivus-landing-page/`).

### Connecting Forms to a Backend (Optional Future Enhancement)
Both forms currently run in **static demonstration mode** (`action="#contact"` / `action="#top"`, `method="get"`). To process submissions in production, update each `<form>` `action` and `method="post"` to point to your backend endpoint or static form service (e.g., Formspree, Web3Forms, or Netlify Forms).

---

## 8. Known Limitations

- **No Backend Form Processing**: Form validation (`required`, `type="email"`, `minlength`) is handled natively by HTML5, and submitted data is not stored or emailed because no backend or JavaScript is used.
- **Mobile Menu Auto-Close**: Because JavaScript is excluded, clicking an anchor link inside the mobile `<details class="mobile-nav">` drawer navigates to the section while leaving the drawer open until the user clicks the menu toggle again.
- **Modern CSS `:has()` Support**: The Testimonials carousel works across browsers via CSS Scroll Snap and anchor links; dynamic Prev/Next arrow swapping and active pagination star highlighting rely on `:has()` (supported in modern Chrome, Edge, Firefox, and Safari).
- **Placeholder Business Details**: Footer contact details (`info@positivus.com`, `555-567-8901`, `1234 Main St, Moonstone City`) and team/testimonial names follow the supplied design template placeholders.
