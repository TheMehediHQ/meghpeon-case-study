# Case Study: Meghpeon (মেঘপিয়ন) — Full-Stack Curated Gift E-Commerce Platform

> **"ভালোবাসা পৌঁছে যাক উপহারে।"**  
> *Delivering love wrapped in gifts.*

- **Live Production URL:** [https://www.meghpeon.shop](https://www.meghpeon.shop)
- **Role:** Solo Full-Stack Engineer (End-to-End Architecture, UI/UX, Frontend, Backend, Database & DevOps)
- **Architecture:** Bun Workspace Monorepo (`apps/web`, `apps/api`, `packages/shared`)

---

## 1. Project Overview & Problem Statement

Bangladesh's gifting market is heavily fragmented across social media pages with manual inbox ordering, no unified live parcel tracking, and limited support for customizing gift hampers or attaching handwritten calligraphy notes.

I designed, architected, and built **Meghpeon** from scratch as a solo engineer to deliver a bespoke **"Vintage Bengali Atelier"** e-commerce experience—supporting curated gift boxes, an interactive custom hamper builder, complimentary handwritten notes, Bangladesh-wide checkout (all 8 divisions / 64 districts), live order timeline tracking, and a role-based Admin & Staff management portal.

---

## 2. Tech Stack

| Layer | Technologies & Tools |
| :--- | :--- |
| **Monorepo & Runtime** | **Bun** (v1.3+ Workspaces), **TypeScript** (v5.7+), **Node.js** |
| **Frontend** | **Astro v5** (SSG + React Islands), **React 19**, **Tailwind CSS v3** |
| **Design & Typography** | Custom Vintage Atelier Palette (`parchment`, `burgundy`, `gold`, `espresso`), Google Fonts (`Playfair Display`, `Tiro Bangla`, `Hind Siliguri`, `Inter`) |
| **Backend API** | **Express.js v4**, **Helmet**, **CORS**, Modular MVC/Service Architecture |
| **Database & ODM** | **MongoDB Atlas**, **Mongoose v8** (`User`, `Product`, `Order` schemas) |
| **Validation & Shared Contracts** | **Zod** (shared across frontend forms & backend middleware via `@meghpiyon/shared`) |
| **Authentication & Security** | Custom **Node.js `crypto`** (`scrypt` salted password hashing + `timingSafeEqual` + `HS256` JWT), **RBAC** (`admin`, `moderator`, `employee`, `customer`), **Firebase Auth** (Google & Facebook OAuth) |
| **Analytics & Integrations** | **Meta Pixel** (`ViewContent`, `AddToCart`, `InitiateCheckout`), **WhatsApp** direct order confirmation |
| **Deployment & DevOps** | **Vercel Services** (Astro static frontend + Express serverless API), **Docker** (multi-stage `Dockerfile` for containerized API) |

---

## 3. System Architecture (Monorepo)

```text
meghpion/
├── apps/
│   ├── web/            # Astro v5 + React 19 + Tailwind CSS storefront & Admin Portal
│   └── api/            # Express.js v4 + Mongoose REST API (/api/v1 & /api/health)
├── packages/
│   └── shared/         # Shared Zod schemas, constants (divisions, categories, statuses), & TS types
└── vercel.json         # Vercel Services orchestration (API + Web rewrites)
```

- **`apps/web` (Astro + React Islands):** Static-first storefront for fast load times and SEO, hydrating interactive flows (Custom Gift Builder, Cart, Checkout, Customer Auth, Admin Portal) only where needed with React 19 and TypeScript.
- **`apps/api` (Express + Mongoose):** Versioned REST API (`/api/v1/health`, `/auth`, `/products`, `/orders`) with centralized `AppError` handling, Zod request validation middleware, and JWT + role-guard middleware (`requireAuth`, `requireRole`).
- **`packages/shared` (`@meghpiyon/shared`):** Single source of truth for Zod schemas (`CreateOrderSchema`, `CreateStaffSchema`, `LoginSchema`, `RegisterSchema`), brand constants, product categories, Bangladesh divisions, and inferred TypeScript types.

---

## 4. Key Features Implemented

1. **Interactive Custom Gift Hamper Builder (`/build-gift`):**
   - Customers select a presentation box, pick individual gift items, add recipient details & a handwritten card message, and persist the configured hamper to `localStorage` for seamless checkout.
2. **Real-Time Bag & Frictionless Checkout (`/cart`, `/checkout`):**
   - Persistent `localStorage`-backed shopping bag synced live with the Header bag badge via custom browser events.
   - Supports **Cash on Delivery (COD)** and **Manual bKash / Nagad Send Money** (capturing sender phone & `TrxID` in order notes for instant admin verification without merchant gateway overhead).
   - Validated against Bangladeshi phone regex (`01[3-9]\d{8}`) and division/address schemas.
3. **Live Parcel Timeline & WhatsApp Confirmation (`/track-order`):**
   - Customers track orders by order number (`MP-xxxxx`) with step-by-step timestamps, locations, and a one-click pre-filled **WhatsApp confirmation** link.
4. **Role-Based Admin & Staff Portal (`/admin`):**
   - Protected dashboard for `admin`, `moderator`, and `employee` roles.
   - Full **Product CRUD**, **Order & Payment Status Management** (automatically appending parcel tracking timeline events), **Staff Account Creation & Password Reset**, and self-service password updates.

---

## 5. Key Engineering Challenges & Solutions

- **Serverless ESM/CJS Mismatch on Vercel (`FUNCTION_INVOCATION_FAILED`):**
  - *Problem:* Vercel's `@vercel/backends` picked up `tsc`-compiled ESM `dist/app.js` without a `"type": "module"` context in `/var/task`, causing `SyntaxError: Cannot use import statement outside a module`.
  - *Solution:* Configured `apps/api` build scripts to typecheck with `tsc --noEmit` and bundle a self-contained CommonJS entrypoint (`dist/app.cjs` + `dist/_vercel.cjs`) via `bun build --format=cjs`, while keeping ESM `dist/server.js` for standalone/Docker runs.
- **Astro SSG Build Hanging on Localhost API (`ECONNREFUSED`):**
  - *Problem:* During static site generation on Vercel without a running local backend, `fetchProducts` attempted to reach `127.0.0.1:5000`.
  - *Solution:* Added environment-aware origin resolution (`hasServerApiOrigin()`) in `apps/web/src/lib/api.ts` so SSG builds safely skip unavailable localhost fetches and use static fallbacks without failing builds.
- **Production CORS & Field-Level Validation UX:**
  - *Problem:* Production requests from `https://www.meghpeon.shop` were blocked by default localhost CORS settings, and Zod validation errors surfaced only generic `"Validation failed"` messages.
  - *Solution:* Updated Express CORS origin matching for `meghpeon.shop`, `*.meghpeon.shop`, and `*.vercel.app`, and added `extractApiError()` on the frontend to display exact field-level Zod issues directly inside modals and checkout alerts.

---

## 6. Resume Summary

> Architected and shipped **Meghpeon** (`meghpeon.shop`), a bilingual full-stack gift e-commerce platform using Bun Monorepo, Astro v5, React 19, Express.js, MongoDB/Mongoose, and Zod—featuring a custom gift hamper builder, live order tracking, custom `scrypt` + JWT RBAC admin portal, and serverless deployment on Vercel.
