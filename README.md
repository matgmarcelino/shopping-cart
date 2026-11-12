# Shopping Cart

A storefront single-page app built with React and React Router. Products are loaded from the [Fake Store API](https://fakestoreapi.com/), and the cart persists between visits.

**Live demo:** https://matgmarcelino.github.io/shopping-cart/

## Features

- **Client-side routing:** Home, Shop, and Cart pages with React Router's data router, nested layout routes, and a custom 404/error page
- **Shared cart state:** one layout route owns the cart and passes it to every page through outlet context
- **Persistent cart:** the cart is saved to `localStorage` and restored on reload
- **Quantity controls:** pick a quantity before adding, then edit or remove items from the cart
- **Live cart badge:** the navbar item count updates as you shop
- **Animated navigation:** the active-link pill slides between tabs with React's `<ViewTransition>`
- **Accessible markup:** semantic landmarks, labelled controls, and `aria-live` cart totals
- **Responsive:** separate mobile layout
- **CI/CD:** every push to `main` is linted, built, and deployed to GitHub Pages, with a `404.html` fallback so deep links like `/cart` work

## Tech stack

- [React 19](https://react.dev/)
- [React Router](https://reactrouter.com/)
- [Vite](https://vite.dev/)
- [Biome](https://biomejs.dev/) for linting and formatting
- GitHub Actions + GitHub Pages

## Getting started

Requires Node.js 20.19+ or 22.12+.

```bash
git clone git@github.com:matgmarcelino/shopping-cart.git
cd shopping-cart
npm install
npm run dev
```

Then open the URL Vite prints (usually http://localhost:5173/shopping-cart/).

## Scripts

| Command           | Description                       |
| ----------------- | --------------------------------- |
| `npm run dev`     | Start the Vite dev server         |
| `npm run build`   | Build for production into `dist/` |
| `npm run preview` | Preview the production build      |
| `npm run lint`    | Lint with Biome                   |
| `npm run format`  | Format with Biome                 |
| `npm run check`   | Lint, format and organize imports |

## Project structure

```
src/
├── main.jsx              # Entry point
├── router.jsx            # Route tree
├── hooks/use-products.jsx  # Fetches products from the Fake Store API
├── components/
│   ├── Layout.jsx        # Owns cart state, renders Navbar + <Outlet>
│   ├── Navbar.jsx
│   ├── ErrorPage.jsx
│   ├── homepage/
│   ├── shoppage/
│   └── cartpage/
└── styles/               # Per-component CSS, theme variables, reset
```
