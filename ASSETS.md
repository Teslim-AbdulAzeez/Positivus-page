# Positivus Landing Page — Asset Documentation

This document records all local visual assets, typography files, vector logos, illustrations, photographs, and their usage throughout the Positivus Digital Marketing Agency landing page.

---

## 1. Typography (Local Fonts)

Per project requirements, all fonts are stored locally in `assets/fonts/` with zero external CDN dependencies.

| Asset File                                  | Format           | Weights Covered                                              | License                     | Usage                                    |
| ------------------------------------------- | ---------------- | ------------------------------------------------------------ | --------------------------- | ---------------------------------------- |
| `assets/fonts/space-grotesk-variable.woff2` | WOFF2 (Variable) | 300 to 700 (Regular 400, Medium 500, SemiBold 600, Bold 700) | SIL Open Font License (OFL) | Primary site typography via `@font-face` |

---

## 2. Brand Identity & Logos

| Asset File                         | Format | Dimensions | Usage                        | Source / Description                                                    |
| ---------------------------------- | ------ | ---------- | ---------------------------- | ----------------------------------------------------------------------- |
| `assets/favicon.svg/positivus.svg` | SVG    | 220 x 56   | Header Navigation Brand Logo | Official Positivus logo mark (black) with star flower icon and wordmark |
| `assets/logos/Vector01.svg`        | SVG    | 253 x 253  | Brand Decoration             | Positivus 8-pointed star in Charcoal (`#191A23`)                        |
| `assets/logos/Vector02.svg`        | SVG    | 142 x 142  | Favicon & Testimonial Stars  | Positivus 8-pointed star in Lime Green (`#B9FF66`)                      |

---

## 3. Partner / Client Logos

All logos are presented in monochrome grayscale across the client trust banner.

| Asset File                 | Format | Brand    | Usage           |
| -------------------------- | ------ | -------- | --------------- |
| `assets/logos/amazon.svg`  | SVG    | Amazon   | Partner logo 01 |
| `assets/logos/dribble.svg` | SVG    | Dribbble | Partner logo 02 |
| `assets/logos/hubSpot.svg` | SVG    | HubSpot  | Partner logo 03 |
| `assets/logos/notion.svg`  | SVG    | Notion   | Partner logo 04 |
| `assets/logos/netFlix.svg` | SVG    | Netflix  | Partner logo 05 |
| `assets/logos/zoom.svg`    | SVG    | Zoom     | Partner logo 06 |

---

## 4. Illustrations & Hero Graphics

| Asset File                       | Format | Dimensions  | Location                                | Description                                                                                               |
| -------------------------------- | ------ | ----------- | --------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `assets/images/Illustration.png` | PNG    | 1201 x 1030 | Hero Section                            | Lime green & dark megaphone with orbital rings and social icons                                           |
| `assets/images/contact.png`      | PNG    | 718 x 789   | CTA Banner ("Let's make things happen") | Character face, geometric wireframe ellipses, and decorative stars (named contact.png in original export) |
| `assets/images/Mask group.png`   | PNG    | 1300 x 1297 | Contact Us Section                      | Radiating sunburst ray graphic layered with Vector01.svg & Vector02.svg stars                             |

---

## 5. Service Card Vector Illustrations

| Asset File                       | Format | Service Title              | Theme                                                               |
| -------------------------------- | ------ | -------------------------- | ------------------------------------------------------------------- |
| `assets/images/optimization.svg` | SVG    | Search engine optimization | Magnifying glass inspecting interconnected nodes and smile icon     |
| `assets/images/advertising.svg`  | SVG    | Pay-per-click advertising  | Browser window with cursor click starburst                          |
| `assets/images/marketing.svg`    | SVG    | Social Media Marketing     | Browser window with floating likes, heart badges, and 5-star rating |
| `assets/images/email.svg`        | SVG    | Email Marketing            | Flying mail envelopes passing through transmission portal           |
| `assets/images/content.svg`      | SVG    | Content Creation           | Stacked document cards with content wireframes                      |
| `assets/images/analytics.svg`    | SVG    | Analytics and Tracking     | Dashboard screens with bar charts, pie charts, and trend graphs     |

---

## 6. Team Member Photographs

Pre-masked portraits featuring the signature Positivus 4-petal lime green background with dark drop shadow.

| Asset File                  | Format | Dimensions | Team Member    | Role                    |
| --------------------------- | ------ | ---------- | -------------- | ----------------------- |
| `assets/images/team-01.png` | PNG    | 212 x 206  | John Smith     | CEO and Founder         |
| `assets/images/team-02.png` | PNG    | 206 x 206  | Jane Doe       | Director of Operations  |
| `assets/images/team-03.png` | PNG    | 206 x 206  | Michael Brown  | Senior SEO Specialist   |
| `assets/images/team-04.png` | PNG    | 206 x 206  | Emily Johnson  | PPC Manager             |
| `assets/images/team-05.png` | PNG    | 206 x 206  | Brian Williams | Social Media Specialist |
| `assets/images/team-06.png` | PNG    | 206 x 206  | Sarah Kim      | Content Creator         |

---

## 7. Inline Icons (Generated via Pure SVG)

To adhere to the zero-dependency, zero-external-library rule, the following icons are inlined directly into the semantic HTML:

1. **White Positivus Logo** for the dark footer (`fill="#FFFFFF"`).
2. **Social Media Icons**: LinkedIn (`in`), Facebook (`f`), Twitter (`x` / bird) within circular badges.
3. **Action Arrows**: 45-degree up-right diagonal arrow (`↗`) for cards and links.
4. **Accordion Toggles**: Plus (`+`) and Minus (`−`) vector lines.
5. **Carousel Controls**: Left arrow (`←`) and Right arrow (`→`) linked to corresponding slides.
6. **Mobile Navigation**: 3-bar hamburger icon (`☰`) inside `<summary>` element.
