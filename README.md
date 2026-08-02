# MATJARNA — Online Electronics Store

Modern, accessible e-commerce storefront built with Next.js App Router and TypeScript that demonstrates a full shopping flow (browse categories & products, authentication, cart, checkout) and a simple admin area. Intended as an educational / demo project and a starter template for electronics marketplaces.

## Key value
- Clean, component-driven UI and responsive layouts for product discovery.
- Realistic app structure showing integration points: API client, middleware-based route protection, global state via React Context, and an admin area.
- Lightweight, production-capable stack (Next.js + Tailwind) ready for deployment to Vercel.

## Features
- Category and product browsing with image fallbacks and rich cards.
- Authentication flows and protected routes (login/register, profile, checkout).
- Global shopping cart using React Context for persistent cart state.
- Simple admin area for management pages (layout and admin page present).
- API integration and proxy rewrites (configured via `next.config.ts`).
- Accessibility-minded markup and SEO-friendly server rendering with the App Router.

## Stack
- Languages: TypeScript, React
- Framework / runtime: Next.js (App Router)
- Styling: Tailwind CSS + PostCSS
- Notable libraries: Lucide-React (icons), React Context for global state

## Project layout (top-level)
```
app/                    — Next.js App Router (pages, layouts, routes)
  layout.tsx            — root layout (global providers, navbar, footer)
  page.tsx              — landing / home page
  account/              — login/register pages (app/account/page.tsx + subroutes)
  categories/           — categories listing and dynamic [slug] pages
  cart/                 — cart page and checkout area
  admin/                — admin layout and admin page
components/             — reusable UI components
  Navbar.tsx
  Footer.tsx
  ProductCard.tsx
  CategoryCard.tsx
  ProtectedRoute.tsx
context/                — React Context providers
  AuthContext.tsx       — auth state & helpers
  CartContext.tsx       — cart state & persistence
lib/                    — utilities and API client
  api.ts                — API wrappers / fetch helpers
  auth-utils.ts         — auth helpers
middleware.ts           — route protection and redirects
next.config.ts          — image domains and API rewrite/proxy configuration
public/                 — static assets (brand images, logos)
package.json / tsconfig.json / postcss.config.mjs / eslint.config.mjs
```

How it fits together
- The App Router (app/) defines the UI surface. `layout.tsx` composes global providers (AuthContext, CartContext) and common UI (Navbar, Footer).
- Pages fetch data via the `lib/api.ts` client which targets proxied backend routes defined in `next.config.ts`.
- `middleware.ts` enforces authentication on protected routes (e.g., checkout, profile, category pages) and performs friendly redirects for unauthenticated users.

## Important files
- app/layout.tsx — application root, where providers and UI shell are mounted.
- app/page.tsx — landing/home page with categories and partner brand sections.
- context/AuthContext.tsx — authentication provider and helpers used across the app.
- context/CartContext.tsx — cart provider: add/remove items, persist cart, compute totals.
- lib/api.ts — centralized API helper used by pages and components.
- middleware.ts — route protection logic.
- next.config.ts — image domains and API rewrite rules (example proxied backend: `http://matjarna.runasp.net/api/` referenced in project).

## Local development

1. Install dependencies
```
npm install
# or
yarn install
```

2. Run development server
```
npm run dev
# or
yarn dev
```

3. Open in browser
http://localhost:3000

Notes
- The project uses Next.js App Router patterns (server components and client components where appropriate). Check `app/` for route implementations.
- API routes are expected to be proxied / rewritten by `next.config.ts`. If you run against an external backend, mirror the rewrite rules or update `lib/api.ts` to point to your API.

## Deployment
- Recommended: Vercel for zero-config Next.js deployments.
- Ensure any backend API the app talks to is reachable from production or update proxy rules in `next.config.ts`.

## Contributing & Extending
This repository is intended as a demonstration/learning project. To extend:
- Add product management endpoints to the backend or mock them in `lib/api.ts`.
- Harden auth flows (JWT refresh, secure cookies) in `context/AuthContext.tsx` and `lib/auth-utils.ts`.
- Expand the admin area (app/admin) with pages for product/category management.

## License
For educational and demonstration purposes.

---

“Your Ultimate Hub for Electronics” — a concise, accessible foundation for building a modern e-commerce storefront with Next.js and TypeScript.
