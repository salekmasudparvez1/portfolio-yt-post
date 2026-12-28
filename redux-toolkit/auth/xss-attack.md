---
title: "Stop XSS Token Theft in Next.js + Redux Toolkit (Memory Access Token + HttpOnly Cookie Guide)"
slug: "xss-attack"
topic: "redux-toolkit"
updated_at: "2026-12-28T15:04:27.046Z"
---
![images my7eqyhz](https://raw.githubusercontent.com/salekmasudparvez1/portfolio-yt-post/main/redux-toolkit/assets/images-my7eqyhz.jpg)


## Why `localStorage` Is Dangerous for Tokens

Where you store your tokens decides whether an XSS attack is a minor bug or a total account takeover:

* **`localStorage` / `sessionStorage`:** Accessible to any JavaScript running on your page (`localStorage.getItem()`). One injected script steals your token forever. **Unsafe.**
* **Normal Cookies (without `HttpOnly`):** Accessible via `document.cookie` AND sent automatically by the browser. Vulnerable to both XSS and CSRF. **Unsafe.**
* **Redux Memory (Access Token):** Lives strictly inside JavaScript memory scope and vanishes when the tab closes or reloads. Safe for short-lived tokens (5–15 minutes).
* **`HttpOnly; Secure` Cookie (Refresh Token):** The browser completely blocks JavaScript from reading it. XSS scripts cannot steal it, and `SameSite=Lax` mitigates CSRF. Safe for long-lived tokens (7–30 days).

---

## Step 1: Store the Access Token Only in Redux Memory

Create an auth slice that **never** touches `localStorage` or `sessionStorage`.

```ts
// store/features/authSlice.ts
import { createSlice, PayloadAction } from "@reduxjs/toolkit";

interface User {
  id: string;
  name: string;
  email: string;
  role: string;
}

interface AuthState {
  accessToken: string | null;
  user: User | null;
  isAuthenticated: boolean;
}

const initialState: AuthState = {
  accessToken: null,
  user: null,
  isAuthenticated: false,
};

const authSlice = createSlice({
  name: "auth",
  initialState,
  reducers: {
    setCredentials: (
      state,
      action: PayloadAction<{ accessToken: string; user?: User }>
    ) => {
      state.accessToken = action.payload.accessToken;
      if (action.payload.user) state.user = action.payload.user;
      state.isAuthenticated = true;
    },
    logout: (state) => {
      state.accessToken = null;
      state.user = null;
      state.isAuthenticated = false;
    },
  },
});

export const { setCredentials, logout } = authSlice.actions;
export default authSlice.reducer;

```

---

## Step 2: Single-Flight Token Refresh in RTK Query

Your RTK Query `baseApi` should do three things automatically:

1. Send `credentials: "include"` so the browser attaches the `HttpOnly` refresh cookie.
2. Attach the in-memory `accessToken` to the `Authorization: Bearer` header.
3. Use a single-flight lock (`refreshPromise`) so if 5 requests return `401 Unauthorized` simultaneously, `/auth/refresh` is called only **once**.

```ts
// store/api/baseApi.ts
import {
  BaseQueryFn,
  FetchArgs,
  FetchBaseQueryError,
  createApi,
  fetchBaseQuery,
} from "@reduxjs/toolkit/query/react";
import type { RootState } from "../store";
import { setCredentials, logout } from "../features/authSlice";

const rawBaseQuery = fetchBaseQuery({
  baseUrl: process.env.NEXT_PUBLIC_API_URL,
  credentials: "include",
  prepareHeaders: (headers, { getState }) => {
    const token = (getState() as RootState).auth.accessToken;
    if (token) headers.set("Authorization", `Bearer ${token}`);
    return headers;
  },
});

let refreshPromise: Promise<any> | null = null;

const baseQueryWithReauth: BaseQueryFn<
  string | FetchArgs,
  unknown,
  FetchBaseQueryError
> = async (args, api, extraOptions) => {
  let result = await rawBaseQuery(args, api, extraOptions);

  if (result.error && result.error.status === 401) {
    if (!refreshPromise) {
      refreshPromise = Promise.resolve(
        rawBaseQuery({ url: "/auth/refresh", method: "POST" }, api, extraOptions)
      ).finally(() => {
        refreshPromise = null;
      });
    }

    const refreshResult = await refreshPromise;

    if (refreshResult?.data) {
      const data = refreshResult.data as { access_token: string };
      api.dispatch(setCredentials({ accessToken: data.access_token }));
      result = await rawBaseQuery(args, api, extraOptions);
    } else {
      api.dispatch(logout());
      api.dispatch(baseApi.util.resetApiState());
    }
  }

  return result;
};

export const baseApi = createApi({
  reducerPath: "baseApi",
  baseQuery: baseQueryWithReauth,
  endpoints: () => ({}),
});

```

---

## Step 3: Restore the Session on Page Reload

Because the access token lives in memory, refreshing the browser clears it. Wrap your app in a lightweight client initializer that silently hits `/auth/refresh` once on mount using the `HttpOnly` cookie:

```tsx
// components/AuthInitializer.tsx
"use client";

import { useEffect, useState } from "react";
import { useDispatch } from "react-redux";
import { setCredentials, logout } from "@/store/features/authSlice";

export function AuthInitializer({ children }: { children: React.ReactNode }) {
  const dispatch = useDispatch();
  const [ready, setReady] = useState(false);

  useEffect(() => {
    const restoreSession = async () => {
      try {
        const res = await fetch(`${process.env.NEXT_PUBLIC_API_URL}/auth/refresh`, {
          method: "POST",
          credentials: "include",
        });
        if (res.ok) {
          const data = await res.json();
          dispatch(
            setCredentials({ accessToken: data.access_token, user: data.user })
          );
        } else {
          dispatch(logout());
        }
      } catch {
        dispatch(logout());
      } finally {
        setReady(true);
      }
    };

    restoreSession();
  }, [dispatch]);

  if (!ready) return null;
  return <>{children}</>;
}

```

---

## Step 4: Set Hardened Backend Cookies

When your backend sets the refresh cookie on login or refresh, make sure it includes all four flags:

```http
Set-Cookie: refresh_token=<TOKEN>; HttpOnly; Secure; SameSite=Lax; Path=/auth/refresh; Max-Age=604800

```

* **`HttpOnly`** blocks `document.cookie` access.
* **`Secure`** ensures HTTPS-only transport.
* **`SameSite=Lax`** protects against cross-site request forgery.
* **`Path=/auth/refresh`** ensures the cookie is never sent unnecessarily to other API routes.

---

## Step 5: Lock Down Next.js with Security Headers

Add strict HTTP security headers in `next.config.ts` to block clickjacking, MIME-sniffing, and unauthorized script execution:

```ts
// next.config.ts
import type { NextConfig } from "next";

const securityHeaders = [
  { key: "X-Content-Type-Options", value: "nosniff" },
  { key: "X-Frame-Options", value: "DENY" },
  { key: "Referrer-Policy", value: "strict-origin-when-cross-origin" },
  { key: "Permissions-Policy", value: "camera=(), microphone=(), geolocation=()" },
  {
    key: "Strict-Transport-Security",
    value: "max-age=63072000; includeSubDomains; preload",
  },
  {
    key: "Content-Security-Policy",
    value:
      "default-src 'self'; script-src 'self'; object-src 'none'; base-uri 'self'; frame-ancestors 'none';",
  },
];

const nextConfig: NextConfig = {
  async headers() {
    return [{ source: "/(.*)", headers: securityHeaders }];
  },
};

export default nextConfig;

```

---

## 4 Quick Habits That Prevent Real-World XSS

1. **Sanitize raw HTML:** Never pass user content directly into `dangerouslySetInnerHTML`. Run it through `isomorphic-dompurify` first.
2. **Block `javascript:` URLs:** Validate dynamic `href` and `src` values so they only start with `https://`, `http://`, or `/`.
3. **Never leak secrets with `NEXT_PUBLIC_`:** Anything prefixed with `NEXT_PUBLIC_` is bundled directly into client-side JavaScript.
4. **Reset RTK Query cache on logout:** Always dispatch both `logout()` and `baseApi.util.resetApiState()` so private user data is wiped from memory immediately.

---

**Final Takeaway:** Keep short-lived access tokens in memory, keep refresh tokens in `HttpOnly` cookies, and back it up with strict CSP headers. Even if an attacker finds an XSS vector, they can no longer walk away with your users' permanent sessions.

*Written by Salek Masud Parvez — Full-Stack Web & AI Developer (`salekmasudparvez@gmail.com`)*
