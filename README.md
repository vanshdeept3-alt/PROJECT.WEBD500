# ShopSphere — Pure HTML5 & CSS3 E-Commerce Website

A multi-page, responsive e-commerce web project modeled after Amazon's navigation, catalog layout, product detail view, shopping cart, checkout, and order-tracking flows. Built **strictly with HTML5 and CSS3 (zero JavaScript)** so it runs offline in any browser directly via `index.html`.

## Folder Structure

```text
shopsphere-ecommerce/
├── index.html          # Homepage (navbar, hero carousel, category cards, deals, best sellers, footer)
├── products.html       # Product catalog with pure CSS category filter pills & sidebar filters
├── product.html        # Product detail page (CSS gallery switcher, color swatches, buy box, reviews)
├── cart.html           # Shopping cart with pre-populated items, quantity UI, summary box
├── checkout.html       # Multi-step checkout with HTML5 validation, <details> payment accordion, :target confirmation modal
├── signin.html         # Pure CSS tabbed Sign In / Create Account form
├── orders.html         # Returns & Orders history with CSS status filter tabs
├── css/
│   └── style.css       # Shared stylesheet using CSS custom properties, Flexbox, Grid, responsive queries
└── assets/             # Offline-ready vector SVG product illustrations
```

## Key HTML5 & CSS3 Features Demonstrated (Great for Viva)

1. **Semantic HTML5**: `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`, `<details>`/`<summary>`, breadcrumbs, and accessible `aria-*` labels.
2. **Modern CSS Layout**: CSS Grid for category quads, product grids, 3-column PDP, cart & checkout; Flexbox for navbars, badges, and buttons; sticky Buy Box and Filter Sidebar.
3. **Pure CSS Interactivity (Zero JavaScript)**:
   - Slide-out **"All" sidebar drawer** using the checkbox hack (`#sidebar-toggle:checked`)
   - **Hero promotional carousel** with radio buttons, prev/next arrows, and indicator dots
   - **Account hover dropdown** using `:hover` and `:focus-within`
   - **Category filtering** on `products.html` and **order status tabs** on `orders.html` using radio inputs + general sibling combinator (`~`)
   - **Product image gallery & color swatches** on `product.html`
   - **Payment method accordion** using native HTML `<details>`/`<summary>`
   - **Order confirmation modal** on `checkout.html` using `:target`
4. **Responsive Design**: Media queries adapt cleanly across desktop, tablet (`1160px`, `900px`), and mobile (`640px`).
5. **100% Offline Ready**: All product visuals are local SVGs in `assets/`, so no external CDN or internet connection is needed during grading.

## How to Run

1. Open `index.html` directly in any web browser (Chrome, Edge, Firefox, Safari).
2. Click through the hero carousel, **"All"** menu drawer, **Products** filter pills, **SonicWave Pro** gallery & swatches, **Cart**, **Checkout** confirmation modal, **Orders** tabs, and **Sign In** tabs.

## Customization Ideas

- Replace `ShopSphere` with your own store name and update `Student Name` / `Bengaluru 560001` in the headers.
- Swap any `assets/*.svg` illustration with your own product `.png`/`.jpg` images.
- Update colors in `:root` at the top of `css/style.css` to change the entire theme in seconds.
