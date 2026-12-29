---
title: "Under the Hood: Next.js Auth Middleware (proxy.ts)"
slug: "middleware"
topic: "nextjs"
updated_at: "2026-12-29T16:51:08.774Z"
---
![image my8y09uv](https://raw.githubusercontent.com/salekmasudparvez1/portfolio-yt-post/main/nextjs/assets/image-my8y09uv.png)

## Node 0: Imports & Configuration

Defines the dependencies, route protection lists, and cookie names from environment variables.

```ts
import { jwtVerify } from "jose"; // Edge-compatible JWT verification library
import { NextResponse } from "next/server"; // Response builder for redirects/headers/cookies
import type { NextRequest } from "next/server"; // Type definition for incoming request

// Routes that require a valid session token
const PROTECTED_PREFIXES = ["/dashboard", "/settings"];

// Routes only meant for logged-out users
const AUTH_ROUTES = ["/login", "/register"];

// Read cookie names from .env, with safe fallback defaults
const ACCESS_COOKIE_NAME = process.env.ACCESS_COOKIE_NAME ?? "access_token";
const REFRESH_COOKIE_NAME = process.env.REFRESH_COOKIE_NAME ?? "refresh_token";

```

---

## Node 1: Helper Utilities

### 1A. Route Categorization (`matchesRoute`)

Prevents false positives (e.g., making sure `/dashboard-public` doesn't accidentally match `/dashboard`).

```ts
/**
 * Checks if a request pathname matches a route exactly
 * or is a nested sub-route of it (e.g., /dashboard/profile).
 */
function matchesRoute(pathname: string, route: string) {
  return pathname === route || pathname.startsWith(`${route}/`);
}

```

### 1B. Open-Redirect Protection (`safeInternalPath`)

Sanitizes the `?next=` redirect parameter so attackers cannot redirect users to an external phishing site.

```ts
/**
 * Ensures the post-login redirect target is strictly an internal relative path.
 * Falls back to "/dashboard" if any suspicious pattern or external origin is detected.
 */
function safeInternalPath(path: string) {
  // Block non-root paths, protocol-relative URLs (//evil.com), and backslashes (\)
  if (!path.startsWith("/") || path.startsWith("//") || path.includes("\\")) {
    return "/dashboard";
  }

  // Parse against a dummy internal origin to verify the URL cannot escape it
  const parsed = new URL(path, "https://internal.invalid");
  if (parsed.origin !== "https://internal.invalid") {
    return "/dashboard";
  }

  // Return only the sanitized path, query string, and hash
  return `${parsed.pathname}${parsed.search}${parsed.hash}`;
}

```

---

## Node 2: Token Verification (`isValidToken`)

Cryptographically verifies the JWT signature using `jose` and the `HS256` algorithm.

```ts
/**
 * Verifies a JWT string against JWT_SECRET_KEY.
 * Returns `true` if valid and unexpired, `false` otherwise.
 */
async function isValidToken(token: string | undefined) {
  // Step 1: Fail fast if no cookie value is present
  if (!token) return false;

  // Step 2: Ensure server secret is configured (fail loud in misconfigured envs)
  const secret = process.env.JWT_SECRET_KEY;
  if (!secret) {
    throw new Error("JWT_SECRET_KEY must be configured to verify auth cookies");
  }

  // Step 3: Verify signature, expiration, and explicitly lock algorithm to HS256
  try {
    await jwtVerify(token, new TextEncoder().encode(secret), {
      algorithms: ["HS256"],
    });
    return true;
  } catch {
    // Signature mismatch, expired token, or malformed JWT
    return false;
  }
}

```

---

## Node 3: Security Headers Enforcement (`addSecurityHeaders`)

Attaches defensive HTTP headers to **every** outgoing response—whether it's a redirect or a normal pass-through.

```ts
/**
 * Injects standard security headers onto the outgoing NextResponse.
 */
function addSecurityHeaders(response: NextResponse) {
  // Prevents clickjacking by disallowing the page inside <iframe>
  response.headers.set("X-Frame-Options", "DENY");

  // Stops browsers from MIME-sniffing a response away from the declared content-type
  response.headers.set("X-Content-Type-Options", "nosniff");

  // Sends full referrer on same-origin, only origin on cross-origin HTTPS requests
  response.headers.set("Referrer-Policy", "strict-origin-when-cross-origin");

  // Explicitly disables access to sensitive browser APIs
  response.headers.set(
    "Permissions-Policy",
    "camera=(), microphone=(), geolocation=()",
  );

  // Forces HTTPS for 1 year across all subdomains (production only)
  if (process.env.NODE_ENV === "production") {
    response.headers.set(
      "Strict-Transport-Security",
      "max-age=31536000; includeSubDomains",
    );
  }

  return response;
}

```

---

## Node 4: Main Execution Flow (`proxy`)

Coordinates parsing, authentication evaluation, conditional routing, cookie cleanup, and security headers.

```ts
export async function proxy(request: NextRequest) {
  // --- NODE 4.1: Parse Request & Extract Cookies ---
  const { pathname, search } = request.nextUrl;
  const accessToken = request.cookies.get(ACCESS_COOKIE_NAME)?.value;
  const refreshToken = request.cookies.get(REFRESH_COOKIE_NAME)?.value;

  // --- NODE 4.2: Route Categorization ---
  const isProtectedRoute = PROTECTED_PREFIXES.some((route) =>
    matchesRoute(pathname, route),
  );
  const isAuthRoute = AUTH_ROUTES.some((route) =>
    matchesRoute(pathname, route),
  );

  // --- NODE 4.3: Check Authentication ---
  // Short-circuits: if accessToken is valid, refreshToken is never verified
  const authenticated =
    (await isValidToken(accessToken)) || (await isValidToken(refreshToken));

  // --- NODE 4.4: Conditional Routing Decisions ---

  // BRANCH A: Unauthenticated user trying to access a protected route
  if (isProtectedRoute && !authenticated) {
    const loginUrl = new URL("/login", request.url);
    // Preserve the originally requested path safely so login can redirect back
    loginUrl.searchParams.set("next", safeInternalPath(`${pathname}${search}`));

    const response = NextResponse.redirect(loginUrl);
    // Clear any stale or invalid auth cookies
    response.cookies.delete(ACCESS_COOKIE_NAME);
    response.cookies.delete(REFRESH_COOKIE_NAME);

    return addSecurityHeaders(response);
  }

  // BRANCH B: Authenticated user trying to visit /login or /register
  if (isAuthRoute && authenticated) {
    return addSecurityHeaders(
      NextResponse.redirect(new URL("/dashboard", request.url)),
    );
  }

  // BRANCH C (Default): Public route OR authenticated user on a protected route
  return addSecurityHeaders(NextResponse.next());
}

```

---

## Node 5: Route Matcher Config

Tells Next.js which incoming requests should run through this middleware, skipping API routes, static bundles, and image assets for performance.

```ts
export const config = {
  matcher: [
    // Match everything EXCEPT:
    // - /api/*
    // - /_next/static/*
    // - /_next/image/*
    // - /favicon.ico
    // - static image files (.svg, .png, .jpg, .jpeg, .gif, .webp)
    "/((?!api|_next/static|_next/image|favicon.ico|.*\\.(?:svg|png|jpg|jpeg|gif|webp)$).*)",
  ],
};

```
