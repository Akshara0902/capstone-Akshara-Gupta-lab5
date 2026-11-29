# Wanderly Tours - Travel Agency Website

**Theme:** Travel Agency Website (CSE Web Dev I - Lab Assignment 5, Capstone)
**Author:** Akshara Gupta

A fully responsive static website built with only HTML5 and CSS3 (no JavaScript).

## Sections implemented
- **Header / Nav:** logo, brand name, internal links, "Skip to main content" link
- **Hero banner:** title, tagline, call-to-action button, fade-up keyframe animation
- **Tour packages:** 4 cards in a CSS Grid with images, lists, prices and visual filter chips
- **Itinerary:** 5-day Bali plan using accessible `<details>` accordions with ordered lists
- **Reviews:** 3 traveller testimonials with star ratings
- **Inquiry form:** labelled fields, placeholders, `required` validation, date, select and textarea
- **Footer:** contact links, inline SVG social icons, copyright

## Layout techniques
- Flexbox: header, nav, footer, card content
- CSS Grid: package cards, reviews, form, accordion
- CSS variables in `:root` for colours, fonts, spacing; relative units (rem, %, vh)
- Semantic tags: header, nav, main, section, article, aside, address, footer

## Breakpoints
| Screen | Width | Layout |
|---|---|---|
| Large desktop | 1440px and above | Larger root font, wider padding |
| Desktop | 1025px - 1439px | 4-column package grid |
| Laptop / tablet | up to 1024px | 2-column grids |
| Tablet | up to 768px | Single column, stacked header |
| Phone | up to 480px | Smaller font, full-width buttons |

## Accessibility
Meaningful `alt` text on every image, `aria-label` on nav and icon links, every form field has a `<label>`, good colour contrast, reduced-motion support.

## How to open
1. Download or clone this repository.
2. Double-click `index.html` to open it in any browser (internet needed only for Google Fonts).
3. GitHub Pages link: `https://akshara0902.github.io/capstone-Akshara-Gupta-lab5/`

## Folder structure
```
index.html
style.css
images/   (hero.jpg, bali.jpg, paris.jpg, swiss.jpg, maldives.jpg)
README.md
screenshot-desktop.png
screenshot-mobile.png
```

## Image credits
Photos used for educational purposes in a college lab project.
