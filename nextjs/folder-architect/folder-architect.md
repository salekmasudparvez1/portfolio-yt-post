---
title: "SaaS Folder Architecture | Example"
slug: "folder-architect"
topic: "nextjs"
updated_at: "2026-12-29T17:30:05.795Z"
---
# Scalable Next.js 16 Folder Architecture for Full-Stack SaaS Apps

When building a production SaaS frontend, the difference between a codebase that stays pleasant to work in and one that turns into spaghetti usually comes down to **folder architecture**.

Next.js gives you total flexibility outside of `app/`, which is great—until every developer puts components, types, schemas, and API calls in different places. Here is the clean, feature-driven structure I use for a modern **Next.js 16 + React 19 + Redux Toolkit (RTK Query) + Tailwind CSS v4 + shadcn/ui + Zod 4** stack.

---

## Complete Folder Structure


```text
frontend/
├── AGENTS.md                  # Guidelines/context for AI coding agents
├── components.json            # shadcn/ui configuration
├── eslint.config.mjs          # ESLint 10 configuration
├── next.config.ts             # Next.js configuration
├── package.json
├── pnpm-lock.yaml
├── pnpm-workspace.yaml
├── tsconfig.json
├── README.md
│
├── public/                    # Static assets served at /
│   ├── file.svg
│   ├── globe.svg
│   └── ...
│
└── src/
    ├── proxy.ts               # Next.js 16 request proxy (replaces middleware.ts)
    │
    ├── app/                   # App Router (routing & layouts only)
    │   ├── (auth)/            # Route group: shared auth layout, omitted from URL
    │   │   ├── layout.tsx
    │   │   ├── login/
    │   │   │   └── page.tsx
    │   │   └── register/
    │   │       └── page.tsx
    │   │
    │   ├── (dashboard)/       # Route group: protected dashboard layout
    │   │   └── dashboard/
    │   │       ├── layout.tsx
    │   │       └── page.tsx
    │   │
    │   ├── favicon.ico
    │   ├── globals.css        # Tailwind CSS v4 global styles
    │   ├── layout.tsx         # Root layout (fonts, theme, providers)
    │   └── page.tsx           # Public landing page
    │
    ├── components/
    │   ├── ui/                # Reusable shadcn/ui primitives (button.tsx, etc.)
    │   └── custom/            # App-specific shared UI components
    │
    ├── feature/               # Domain / feature-based modules
    │   ├── auth/
    │   │   ├── authApi.ts     # RTK Query endpoints (login, register, logout)
    │   │   ├── authSlice.ts   # Auth UI/session state slice
    │   │   ├── schema.ts      # Zod 4 validation schemas
    │   │   └── type.ts        # TypeScript interfaces & inferred Zod types
    │   └── dashboard/
    │       ├── dashboardSlice.ts
    │       └── type.ts
    │
    ├── store/                 # Global Redux Toolkit setup
    │   ├── api/
    │   │   └── baseApi.ts     # Base RTK Query createApi() config
    │   ├── hook.ts            # Typed useAppDispatch & useAppSelector
    │   └── store.ts           # Per-request makeStore() factory
    │
    ├── providers/
    │   └── store/
    │       └── StoreProvider.tsx  # Client wrapper holding store via useRef
    │
    └── lib/                   # Shared framework-agnostic helpers
        ├── auth.ts            # Server-side auth utilities
        └── utils.ts           # cn() helper for Tailwind class merging

```

---

## Layer-by-Layer Breakdown

### 1. Root Configuration (`frontend/`)

Everything outside `src/` is strictly configuration and static assets:

* **`pnpm`** manages dependencies via `pnpm-lock.yaml` and `pnpm-workspace.yaml`.
* **`components.json`** configures `shadcn/ui` so generated components land cleanly in `src/components/ui/`.
* **`AGENTS.md`** keeps architecture rules and conventions documented right in the repo for AI assistants.

### 2. The Network Boundary (`src/proxy.ts`)

Next.js 16 replaces the deprecated `middleware.ts` convention with `proxy.ts`. It sits in front of your routes and acts as a lightweight request boundary for:

* Optimistic auth checks (verifying JWT cookies with `jose`)
* Redirecting unauthenticated users away from `/dashboard`
* Redirecting already-logged-in users away from `/login` and `/register`
* Injecting security headers (`X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, `HSTS`)

> **Rule of thumb:** Keep `src/proxy.ts` fast and focused on coarse redirects and headers. Always enforce real role/resource authorization inside your backend API, Server Actions, or server-side data layer.

### 3. Routing & Layouts (`src/app/`)

The `app/` folder stays intentionally thin—its only job is routing, layouts, and composing feature components. Using **route groups** (folders wrapped in parentheses) lets you split layouts without changing the URL:

* **`(auth)/`** serves `/login` and `/register` with a clean, centered auth layout.
* **`(dashboard)/`** wraps `/dashboard` with the sidebar, topbar, and workspace chrome.

### 4. Feature Modules (`src/feature/`)

Instead of grouping files by technical type across huge flat folders (`all-schemas/`, `all-apis/`, `all-slices/`), everything related to a business domain lives together:

* **`authApi.ts`** — RTK Query endpoints injected into `baseApi`.
* **`authSlice.ts`** — Local/global Redux state for that feature.
* **`schema.ts`** — Zod validation schemas shared by forms (`react-hook-form`).
* **`type.ts`** — TypeScript types and `z.infer<typeof ...>` exports.

When you add a new domain (like `products/`, `orders/`, or `billing/`), you just copy that folder pattern.

### 5. State Management (`src/store/` & `src/providers/`)

* **`store/api/baseApi.ts`** defines the single base RTK Query API (`credentials: "include"` for `HttpOnly` cookie auth).
* **`store/store.ts`** exports a `makeStore()` factory instead of a global singleton so SSR/App Router requests never leak state across users.
* **`providers/store/StoreProvider.tsx`** wraps the app in a Client Component using `useRef` to initialize the store once per client lifecycle.

### 6. UI Components (`src/components/`)

Splitting UI into two folders prevents generated code from mixing with business UI:

* **`ui/`** — Untouched or lightly customized `shadcn/ui` primitives (`button.tsx`, `input.tsx`, `dialog.tsx`).
* **`custom/`** — Reusable composite components built specifically for your product.

---

## Why Keeping Everything Under `src/` Matters

Keeping `app/`, `components/`, `feature/`, `store/`, `providers/`, `lib/`, and `proxy.ts` all inside `src/`:

1. Cleanly separates application source code from root config files.
2. Keeps your `@/*` TypeScript path alias pointing to one predictable root (`./src/*`).
3. Makes onboarding, refactoring, and code reviews noticeably faster.

---
