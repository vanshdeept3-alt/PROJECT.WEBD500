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
