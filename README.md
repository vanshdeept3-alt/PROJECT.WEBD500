# ShopSphere — Pure HTML5 & CSS3 E-Commerce Website

A multi-page, responsive e-commerce web project modeled after Amazon's navigation, catalog layout, product detail view, shopping cart, checkout, order-tracking, wish list, and help flows. Built **strictly with HTML5 and CSS3 (zero JavaScript)** so it runs offline in any browser directly via `index.html`.

## Folder Structure

```text
shopsphere-ecommerce/
├── index.html          # Homepage (navbar, hero carousel, category cards, deals, best sellers, footer)
├── products.html       # Product catalog with pure CSS category filter pills & sidebar filters
├── product.html        # Product detail page (CSS gallery switcher, color swatches, buy box, reviews)
├── cart.html           # Shopping cart with pre-populated items, quantity UI, summary box
├── checkout.html       # Multi-step checkout with HTML5 validation, <details> payment accordion, :target confirmation modal
├── signin.html         # Pure CSS tabbed Sign In / Create Account form
├── orders.html         # Returns & Orders history with CSS status filter tabs & mobile sidebar drawer
├── wishlist.html       # Saved Wish List items with stock badges and quick cart links
├── help.html           # Help Center & FAQ page with native <details>/<summary> accordions
├── about.html          # About ShopSphere, FastFree shipping, 7-day returns & student perks
├── css/
│   └── style.css       # Shared stylesheet (custom properties, Grid, Flexbox, print & reduced-motion media queries)
├── assets/             # Offline-ready vector SVG product illustrations & favicon.svg
└── .gitignore          # Standard OS, editor, and temp file ignores
```

## Key HTML5 & CSS3 Features Demonstrated (Great for Viva)

1. **Semantic HTML5**: `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`, `<details>`/`<summary>`, `<table scope="row">`, breadcrumbs, and accessible `aria-*` labels.
2. **Accessibility & UX**:
   - Keyboard-accessible **Skip to main content** links on every page
   - Proper `autocomplete` attributes on checkout and sign-in/registration forms
   - Clear `:focus-visible` focus rings and `@media (prefers-reduced-motion: reduce)` support
   - Custom local SVG favicon (`assets/favicon.svg`) and per-page `<meta name="description">` tags
3. **Modern CSS Layout**: CSS Grid for category quads, product grids, wish list, 3-column PDP, cart & checkout; Flexbox for navbars, badges, and buttons; sticky Buy Box and Filter Sidebar; zero inline styles.
4. **Pure CSS Interactivity (Zero JavaScript)**:
   - Slide-out **"All" sidebar drawer** using the checkbox hack (`#sidebar-toggle:checked`)
   - **Hero promotional carousel** with radio buttons, prev/next arrows, and indicator dots
   - **Account hover dropdown** using `:hover` and `:focus-within`
   - **Category filtering** on `products.html` and **order status tabs** on `orders.html` using radio inputs + general sibling combinator (`~`)
   - **Product image gallery & color swatches** on `product.html`
   - **Payment method accordion** on `checkout.html` and **FAQ accordion** on `help.html` using native `<details>`/`<summary>`
   - **Order confirmation modal** on `checkout.html` using `:target`, complete with close button
   - **`:target` anchor highlight** and `scroll-margin-top` offsets under the sticky header
5. **Responsive & Print-Ready**:
   - Media queries adapt cleanly across desktop, tablet (`1160px`, `900px`), and mobile (`640px`)
   - `@media print` stylesheet strips navigation clutter for clean order receipts and checkout summaries
6. **100% Offline Ready**: All product visuals and the favicon are local SVGs in `assets/`, so no external CDN or internet connection is needed during grading.

## How to Run

1. Open `index.html` directly in any web browser (Chrome, Edge, Firefox, Safari).
2. Explore the hero carousel, **"All"** menu drawer, **Products** filter pills, **SonicWave Pro** gallery & swatches, **Wish List**, **Cart**, **Checkout** confirmation modal, **Orders** tabs, **Help Center** FAQ, **About & Policies**, and **Sign In** tabs.

## Customization Ideas

- Replace `ShopSphere` with your own store name and update `Student Name` / `Bengaluru 560001` in the headers.
- Swap any `assets/*.svg` illustration with your own product `.png`/`.jpg` images.
- Update colors in `:root` at the top of `css/style.css` to change the entire theme in seconds.
