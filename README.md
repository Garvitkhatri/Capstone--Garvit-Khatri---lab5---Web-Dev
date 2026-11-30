# Tiffin Trail: Food Delivery App

**Web Dev I, Lab Assignment 5 (Capstone: Responsive Website Project)**

| | |
|---|---|
| Theme | Food Delivery App: menu page with featured items, category filters and restaurant cards |
| Student | Garvit Khatri |
| Roll number | 2601660023 |
| Email | garvitkhatri05@gmail.com |

A responsive static website built with **HTML5 and CSS3 only**. There is no JavaScript and no CSS framework.
Tiffin Trail, its restaurants, prices, offers and reviews are fictional.

## Screenshots

| Desktop (1440px) | Mobile (390px) |
|---|---|
| ![Desktop view](screenshot-desktop.png) | ![Mobile view](screenshot-mobile.png) |

## Sections implemented

1. **Header and navigation:** logo, brand name, internal links, Help dropdown, cart and sign-up buttons, "Skip to main content" link
2. **Hero banner:** title, tagline, call-to-action buttons and animated illustration
3. **Search bar:** delivery area field and a cuisine list that filters the restaurant cards
4. **Featured items:** three highlighted dishes
5. **Menu:** category filters, "Vegetarian only" and "₹200 or less" switches, 12 dish cards and a cart with item total
6. **Restaurant cards:** six cards with rating, delivery time, cost and an expandable list of popular dishes
7. **Offers:** three coupon cards
8. **How it works:** three ordered steps
9. **Testimonials:** three sample reviews
10. **App promo:** a phone preview drawn with CSS
11. **FAQ:** accordion
12. **Sign-up and enquiry form:** labels, placeholders, required fields and built-in validation
13. **Footer:** navigation, contact links, SVG social icons and copyright

## Layout techniques

- **CSS Grid:** hero, search bar, featured items, menu with sidebar (`grid-template-areas`), dish, restaurant, offer and review cards, form
- **Flexbox:** header, footer, category chips, card contents and alignment
- **CSS variables** in `:root` for colours, fonts, spacing, radius, shadows and transitions
- **Relative units** (`rem`, `em`, `%`, `vw`, `clamp()`) with a root font size
- **Semantic HTML:** `header`, `nav`, `main`, `section`, `article`, `aside`, `figure`, `address`, `footer`

## Breakpoints

| Media query | What changes |
|---|---|
| `min-width: 1600px` | Larger root font size |
| `min-width: 1024px` | Desktop: cart stays visible while scrolling |
| `1024px to 1180px` | Tighter header spacing |
| `max-width: 1023px` | Menu button replaces the navigation; restaurants use two columns |
| `max-width: 768px` | Grids become single column; header items stack |
| `max-width: 480px` | Full-width buttons, compact chips, stacked featured cards |
| `prefers-reduced-motion` | Animations and transitions are switched off |

## Interactivity without JavaScript

| Feature | Technique |
|---|---|
| Category, diet and price filters | Radio buttons and checkboxes with the `:has()` selector |
| Clear filters and Empty cart | `<button type="reset">` |
| Cart rows, item count and total | `:has()` with CSS counters |
| Mobile menu | Checkbox and sibling selectors |
| Help dropdown and FAQ | `<details>` and `<summary>` |
| Form success message | `:target` |

## Visual design

- **Fonts:** Poppins (headings) and DM Sans (body) from Google Fonts
- **Colours:** plum `#2b1230`, tomato `#c92a2a`, marigold `#ffb627`, leaf `#17663f`, blush `#fff0ea`
- **Motion:** `transition: all 0.25s ease`, hover effects and keyframe animations (`rise`, `serve`, `bob`)

## Accessibility and performance

- Meaningful `alt` text on content images; decorative images use empty `alt`
- Every form control has a label; `aria-label` on navigation and icon links
- Visible keyboard focus and a skip link
- All images are original SVG illustrations (small files that stay sharp on any screen)
- Images below the first screen use `loading="lazy"`, with width and height set

## Folder structure

```
├── index.html
├── style.css
├── images/                 SVG illustrations and favicon
├── screenshot-desktop.png
├── screenshot-mobile.png
└── README.md
```

## How to open locally

1. Download or clone this repository.
2. Open `index.html` in a current version of Chrome, Edge, Firefox or Safari (filters need `:has()` support).

An internet connection is only needed for Google Fonts; without it, system fonts are used.

## Live site (optional, GitHub Pages)

In the repository, open **Settings > Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, and save.
The link has the form `https://<github-username>.github.io/<repository-name>/`.

## Limitations

This is a static front-end demo. It does not take orders or payments, and the form sends no data to a server. The delivery area field is visual only.
