# ApexGym — Gym Accessories & Training Gear Store

A modern, responsive 4-page e-commerce website for gym accessories (bags, insulated bottles, lifting straps, gloves, and training gear) built using **only HTML5 and CSS3** — no JavaScript required.

---

## Features

- **4 Connected Pages:** Consistent sticky glassmorphic navbar and footer across all pages (`Home`, `Product`, `Cart`, and `Checkout`).
- **12 Gym Accessory Products:** Responsive CSS Grid catalog (`repeat(auto-fit, minmax(220px, 1fr))`) with equal-height images (`object-fit: cover`), hover zoom effects, category tags, and `SALE` badges.
- **Dynamic Product Detail View (Pure CSS):** Clicking **View** on any product card opens that exact item on `product.html` using anchor links and CSS `:target` / `:has()` selectors.
- **Dark / Light Mode Toggle (Pure CSS):** Working theme switcher in the navbar powered by a hidden checkbox and `:root:has(#theme-toggle:checked)` CSS variables.
- **Shopping Cart & Order Summary:** Styled table with zebra striping (`:nth-child(even)`), horizontal scroll wrapper for mobile screens, and hand-calculated PKR totals.
- **Checkout Form:** Accessible form with clear labels, focus states, `<fieldset>`/`<legend>` payment method radio buttons (`Cash on Delivery` & `Card / Online Payment`), and a city dropdown including **Bahawalpur**.
- **Accessibility & Responsiveness:** Skip-to-content link, `:focus-visible` keyboard outlines, semantic HTML, descriptive `alt` attributes, and media queries for mobile, tablet, and desktop screens.

---

## Project Structure

```text
ApexGym/
├── index.html        # Home page (hero banner, highlights, 12-product grid)
├── product.html      # Dynamic product detail page (all 12 items via :target)
├── cart.html         # Shopping cart table & PKR order summary
├── checkout.html     # Delivery form with city dropdown & payment options
├── style.css         # Shared stylesheet (variables, theme toggle, Grid/Flexbox)
```

---

## Tech Stack

- **HTML5** (Semantic markup & accessible forms)
- **CSS3** (Custom properties, Grid, Flexbox, `:has()`, `:target`, media queries)
- **Hosting:** Deployed via **Vercel**

---

## Run Locally

1. Clone the repository:
   ```bash
   git clone [https://github.com/mohsin03nehan/ApexGym.git](https://github.com/mohsin03nehan/ApexGym.git)
   ```
2. Open the project folder in **VS Code**.
3. Open `index.html` directly in your browser (or use the **Live Server** extension).

---

## Deploy on Vercel

1. Go to [vercel.com](https://vercel.com) and sign in with GitHub.
2. Click **Add New → Project** and import this repository.
3. Keep the default settings (**Framework Preset:** `Other`, **Output Directory:** root `/`).
4. Click **Deploy** — Vercel will serve `index.html` automatically.

---

## Author

**Muhammad Mohsin Nehan**  
- GitHub: [@mohsin03nehan](https://github.com/mohsin03nehan)  
- Portfolio: [mohsinnehan.vercel.app](https://mohsinnehan.me/)
