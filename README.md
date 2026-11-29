# PayZap: Fintech Landing Page

**Theme:** Fintech Dashboard (Web Dev I, Lab Assignment 5, Capstone: Responsive Website Project)

## Description
A responsive, semantic, HTML5 + CSS3 website for a fictional payment company, PayZap.

### Sections implemented
- Header with logo, primary navigation, "Skip to main content" link and a CSS-only mobile menu
- Hero banner with title, tagline, two call-to-action buttons and a slide-in animation
- Supported payment methods strip (Visa, Mastercard, Stripe, PayPal)
- Powerful Features (3 cards) and How It Works (3-step ordered list)
- Real-Time Analytics with a chart image and key stats
- Recent Transactions cards and a 3-plan Pricing section
- Contact / sign-up form with labels, placeholders and `required` fields
- Footer with contact links, SVG social icons and copyright

## Breakpoints and layout techniques
| Breakpoint | Behaviour |
|---|---|
| 1400px and up | Larger root font size and wider container |
| up to 1024px (tablet) | Tighter spacing and gaps |
| up to 768px | Single-column grids, stacked header with hamburger menu |
| up to 480px (mobile) | Full-width buttons, smaller root font size |

- **Flexbox:** header, navigation, buttons, footer, stats, partner logos
- **CSS Grid:** hero, feature/step/transaction/pricing cards, analytics split, contact layout
- **CSS variables** (`:root`) for colours, fonts, spacing; `rem`/`%`/`clamp()` units
- Hover transitions (`transition: all 0.25s ease`) and one `@keyframes` hero animation
- Respects `prefers-reduced-motion`

## How to run
1. Download or clone the repository.
2. Open `capstone-project-payzap.html` in any browser (no build step needed).
3. Optional GitHub Pages link: _add your link here_

## Folder structure
```
payzap/
├── capstone-project-payzap.html
├── payzap-style.css
├── images/ (hero.svg, analytics.svg)
├── README.md
└── screenshot-desktop.png, screenshot-mobile.png (add your own)
```
